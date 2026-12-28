+++
title = "A quest for secure autotype"
date = 2026-12-28

[taxonomies]
tags = ["arcan", "linux"]

[extra]
toc = false
+++

# Introduction

Programmatic user input is one of the basic building blocks for automating common desktop workflows.
In X11 this was used towards great effect with [xdotool](https://github.com/jordansissel/xdotool) as a general automation mechanism and more so for various specific usecases by individual applications. For example a password manager could simply retrieve the window title of the currently active window, search the password database for a matching entry and automatically input the associated password into the target application.

KeepassXC lacked autotype support on Wayland [for a long time](https://github.com/keepassxreboot/keepassxc/issues/2281) and the [PR](https://github.com/keepassxreboot/keepassxc/pull/13359) that purportedly implements it, neither improves the security nor does it keep feature parity with X11. As it is impossible to receive the current [window title on Wayland](https://github.com/flatpak/xdg-desktop-portal/issues/304), there is no automatic password retrieval and the user has to search manually every time. At this point you might as well copy and paste back and forth like in the stone age.

Many people have moved to use the browser extension as a workaround, but this comes with its own downsides.
First of all this browser-centric view completely ignores that passwords also exist in desktop apps.
But even then a browser extension does not make a great security model for a password manager.
The [shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM#element.shadowroot_and_the_mode_option) is not an actual security boundary, even when used in closed mode.
This was once again [recently demonstrated](https://www.terra.security/blog/1leak-1password-autofill-leak), when any webpage could read credentials through a side-channel from the 1password browser extension, because `document.elementFromPoint()` leaks geometry information through the closed shadow root.
[Similar issues](https://github.com/keepassxreboot/keepassxc-browser/issues/2647) have plagued the KeepassXC browser extension in the past and it requires way [too many permissions](https://github.com/keepassxreboot/keepassxc-browser/issues/2588) for me to be comfortable.

# Autotype

To prove that all of this can be done in a secure way, the following [Arcan](https://arcan-fe.com/) demo shows autotype working natively through [KeepassXC](https://github.com/vimpostor/keepassxc/tree/arcan) and [ChiPass](https://codeberg.org/vimpostor/ChiPass/src/branch/arcan), both with manual search in the first half and with window title propagation in the second half of the clip.

{% <video url="https://github.com/user-attachments/assets/dec46d5f-a6dd-41c7-b7fc-1b552805f417"> %}{% </video> %}

Not only is it possible to hold feature parity with the venerable X11, but we can actually improve on it in several different kind of meaningful ways. One of these improvements can already be seen in the clip above in that the entire input occurs instantly and not with a delay between every typed letter, necessary because the [X Kitten Butcher](https://lobste.rs/s/gtbhhc/exploring_fragmentation_wayland#c_utgeav) state machine is too fragile otherwise.

For most cases propagating the window title is a decent enough heuristic for finding a matching entry. In cases where the window title is not reliable enough, it is also possible to manually associate an `arcan_db` entry with an Arcan target to prefer over the window title.
This is possible because Arcan has the primitives to inherit connections rather than just relying on an external connection path and thus already knows the application target on connection initiation rather than relying on [loosely associated](https://wayland.app/protocols/xdg-shell#xdg_toplevel:request:set_app_id) `.desktop` files.

The much more substantial improvement though is that the autotype action does not take the global input path. If there was a popup stealing the focus right before the autotype happens, the window manager would still route the autotype input to the correct window.

As such in the following demo the window manager has been modified to randomly start spawning new windows as soon as the password autotype action is triggered.
For demonstration purposes the autotype action has also been modified to type with a delay instead of instantly.
On top of that the active keyboard is holding down the `f` key to prove that the new windows do indeed receive the active focus.

Despite all of that chaos observe how the autotype input still reaches the intended window unharmed on the left.

{% <video url="https://github.com/user-attachments/assets/752d61f3-6077-4aa0-a82d-3af839d0d02b"> %}{% </video> %}

The password manager provides the password to the window manager over a message, which can inject it fairly trivially as a synthetic event into the target.
For example the following snippet would send a key-down event for the `f` key.

```lua
local t = {
	kind = "digital",
	translated = true,
	digital = true,
	active = true,
	utf8 = 'f',
	devid = 0,
	subid = 0,
	keysym = 102,
	modifiers = 0,
	number = 102
}
target_input(vid, t)
```

The event will only be seen by the receiver client, which means we can route events arbitrarily in the scene graph.

This has actually far more implications than it seems at first glance.
For one, there is no longer a reason to abort an autotype sequence, when a modifier key is [still being held](https://github.com/keepassxreboot/keepassxc-browser/issues/2588) by the user.
But this also opens up many more possibilities as input can be routed arbitrarily quite similar to how audio is routed in a DAW, which makes for example [multiplayer input](#multiplayer-input) trivial to implement.

Note that technically in X11 it was also possible for a client to send input directly to another client using `XSendEvent()`, but this [tainted the event](https://utcc.utoronto.ca/%7Ecks/space/blog/unix/XTwoWaysToSendEvents) as a synthetic event not coming from the main input route, which can be detected at the destination. As major toolkits slowly started ignoring synthetic events, the only way to send fake events remained via `XTest`, which takes the global input route again.
Obviously allowing sending synthetic events to any client is a huge security risk, but X11 always was mechanism over policy.
To play the devil's advocate a bit, you could have always solved these problems the same way that the gaping [security holes](https://gitlab.freedesktop.org/dbus/dbus/-/issues/171) in the combination of Flatpak with dbus are bandaged nowadays, i.e. with a [filtering proxy](https://github.com/flatpak/xdg-dbus-proxy) in-between.

Alas, with [libei](https://libinput.pages.freedesktop.org/libei/) and the [XDG RemoteDesktop Portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html) doubling down on the global input route, the mainline Linux desktop stack has irrevocably lost all hope for a more secure input stack.

# Global shortcuts

Another important feature is the ability to configure a shortcut on a global level.
In Arcan this is really straight forward, the following snippet will announce a shortcut with an optional suggested key to bind to.

```cpp
arcan_event ev {
	.ext = {
		.kind = ARCAN_EVENT(LABELHINT),
		.labelhint = {
			.label = "autotype",
			.initial = key,
			.descr = "Trigger password autotype",
			.idatatype = EVENT_IDATATYPE_DIGITAL,
			.modifiers = nativeModifier(modifiers)
		}
	},
	.category = EVENT_EXTERNAL
};
arcan_shmif_enqueue(cont, &ev);
```

The window manager has the final authority over what to do with the suggestion and can check if the suggested key conflicts with other keybindings. In any case it can decide to ignore it and use a [completely different binding](https://github.com/alevchuk/vim-clutch).

# Multiplayer input

Input routing is a quite powerful mechanism that unlocks a few niche usecases.
This ranges from input multiplexing in the spirit of [xlax](https://hea-www.harvard.edu/~fine/Tech/xlax.html) to completely independent multiplayer input, where multiple connected keyboards can control different windows at the same time.
This is quite useful as now one person can browse the docs or operate a REPL without disturbing another person typing at the same time. Hold on, might pair programming become actually useful now?

{% <video url="https://github.com/user-attachments/assets/8838290c-73eb-485c-8bff-349bc435a61b"> %}{% </video> %}

From a distance the Wayland concept of [multi-seat](https://wayland.freedesktop.org/libinput/doc/latest/seats.html) might appear similar, but the details are rather backwards in all aspects.
As tradition in Wayland demands, the complexity is moved to the client side. Instead of routing happening transparently at the highest level, every single application needs to explicitly support multi-seat, because input is still sent to every client and filtering happens only client-side based on seat id.

One side-effect of this is that outside of major toolkits not many clients support multi-seat and just accept input from all seats and even with toolkits support is [limited](https://gitlab.gnome.org/GNOME/gtk/-/work_items/8327).
The much worse side-effect is that, [once again](https://wayland.freedesktop.org/docs/book/Protocol.html#security-and-authentication), security goes out the window and a malicious client can just listen to every keystroke that was intended for a sensitive application in a completely different seat, [yet](https://linnemanlabs.com/posts/hello-my-name-is-orca/) [another](https://hachyderm.io/@whack/117408414495762273) in-protocol variant of keyboard sniffing.

# Conclusion

Adding the facility to route input independent of the global input stack allows for quite some powerful usecases.
As it turns out we do not actually need to lose all the powerful mechanisms we learned to love from the X11 era. Rather we can replicate them with both feature parity and bring improved security along for the ride.

In recent years it has become very common to add Lua scripting support in various layers of the system layer, such as [wireplumber](https://pipewire.pages.freedesktop.org/wireplumber/), [libinput](https://wayland.freedesktop.org/libinput/doc/latest/lua-plugins.html), [Wayland compositors](https://codeberg.org/river/tinyrwm/src/branch/main/lua) among others.
The powerful lesson learned in Arcan is that combining all of these things in the same API and scene graph gives the user tremendous amount of control, without the need to invent yet another sideband IPC. Indeed, input belongs into the same scene graph alongside video and audio.

It's a shame that Wayland has created the sentiment, that security needs to diminish the level of tinkering that Linux was once so famous for.
This alone has probably set back the year of the Linux desktop by 10 years, and will likely need as many years to repair.
