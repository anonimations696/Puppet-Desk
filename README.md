# Puppet Desk · version 1.12.7 · build 117

Developed by Hate and LaMDA. PNGTuber and 2D VTuber software for Windows, with voice-reactive puppets, multiplayer guests, hand animations and OBS controls.

[**Download the Windows installer**](https://github.com/anonimations696/Puppet-Desk/releases/latest/download/Install-Puppet-Desk.exe) · [Release page](https://github.com/anonimations696/Puppet-Desk/releases/latest)

Run **Install-Puppet-Desk.exe** for a new installation. Existing users: close Puppet Desk and open **Puppet Desk** or **Update Puppet Desk** to update. The installed programs include **Puppet Desk.exe** and **Update Puppet Desk.exe**. No GitHub account is needed for public downloads.

An owner-issued activation code is required. Accept the [licence agreement](EULA.txt), then contact [@DemonSir696 on X](https://x.com/DemonSir696) privately with your request number. Existing valid activations remain valid. The licensing and offline-revocation rules are unchanged.

## New in this release

- **Hand repair:** clear the current hand safely and reload hands in Animation Studio. Movie selections are retained while loading.


- **Clear current hand:** remove the loaded left or right hand and its toggle hotkey from the Hand Hotkey Board. Saved artwork remains available.


- **Static hand hotkeys:** Hold / release keeps a hand visible until pressed again, then restores the default hand.
- **Edit static pose:** open a hand from the Hotkey Board in Studio, resize and position it, then click Save static pose.


- **Default hands:** set or clear a default per view in Live Hand Puppeteering or Hand Animation Studio. The default returns after a hotkey gesture finishes or stops.
- **Keyframe preview:** clicking a keyframe and scrubbing immediately displays the hand at that time for editing.


- **Performance:** idle previews avoid redundant redraws and hand controls refresh less often. Animation completion and guest capture resizing remain immediate.
- **Hats:** load and position hats per view, then toggle one hat across all views with a single hotkey. Hotkey conflicts are checked across Puppet Desk.
- **Transparent OBS output:** reconnect after startup when configured.
- **Hand Studio:** explicitly load saved animations before editing, and interrupt prior hand playback when another hand hotkey is triggered.

Licensing and the EULA remain unchanged. New installations require an owner-issued activation code. Existing valid activations remain valid.

## Build 106 changes

- **Empty Studio on opening:** hands and saved animations must be explicitly loaded before editing. Reopening or changing character, profile or facing clears the editing selection without clearing live hands.
- **Typed size and rotation:** enter signed size changes or rotation degrees beside the sliders.
- **Copy traits / Paste traits:** choose size, rotation and/or position; other keyframe properties stay unchanged. Undo and redo are supported.
- **Delete saved hand:** preview the current view’s animations, confirm deletion, and clear their assigned hotkeys.
- **Cut:** the renamed clip-splitting button.

## User manual

Sections use the names shown in the controls. Use Ctrl+F to find a function.

## PUPPET DESK — BUILD 106 / PUBLIC VERSION 1.12.0

Build 106 features are available in both editions. This is the public edition. Its settings and OBS window names remain unchanged.

## HAND ANIMATION STUDIO — BUILD 106

Opening or reopening the Studio starts with no editing hand loaded. Animation name is blank; the library shows Saved hands. Existing live puppet hands keep their setup, but are hidden from the Studio preview and cannot be edited there until explicitly loaded. Changing character, puppet profile, or facing also clears the Studio selection.

Load Left hand / Load Right hand: browse for a file. Saved hands / Load saved: select an existing animation and explicitly load it. Import hands and Paste hand also load an editing hand. Opening the dropdown alone does not load or change anything.

Size / Rotate text fields: type a signed size change (0, +17, -8) or a rotation in degrees, then press Enter or leave the field. Size uses the same zero reference as its slider. Invalid text restores the current value; values outside the slider range are clamped. Loaded keyframe edits save automatically, as slider edits do.

Copy traits: select a blue keyframe, open Copy traits, tick Size, Rotation and/or Position, then Copy. Select another keyframe and click Paste traits. Only the selected traits change; timing, artwork, mirror, pivot and visibility are preserved. Undo keyframe reverses the paste. Ctrl+C/Ctrl+V still copy/paste the complete keyframe.

Cut: the renamed Split at playhead button cuts an image clip at the orange playhead. Existing motion keys stay in place.

Delete saved hand: opens a list for the current character and front, shared side, or back view. Select an animation and use Play/Stop to preview it without loading it into the live puppet. Click Delete and confirm Yes. The saved animation and its assigned hotkeys are removed, including assignments in the character's three puppet profiles for that view. Original image/movie files and other characters/views remain. The default confirmation choice is No.

## HAND OFF / ANIMATION PLAYBACK (BUILD 105)

Turning a hand Off in Hand Animation Studio, Live Hand Puppeteering or the
Hand Hotkey Board keeps its resting pose hidden. Playing a saved animation
temporarily shows its frames, then hides the hand again when a non-looping
animation finishes. A looping animation continues until stopped or turned Off.
Pause holds the current animation pose; Stop returns to the original On/Off state.
Turning Off during playback cancels playback and leaves the hand hidden.

Reloading a saved hand (including the first library entry), choosing another
saved hand, resetting its pose or refreshing the windows preserves Off.
Selecting a keyframe does not turn an Off hand on. Use Hand on / the board's Off
button to enable it again. The other hand's state is independent. Initial loading
into an empty hand layer still shows the hand normally.

## COPY PUPPET / PASTE PUPPET (BUILD 104)

Right-click a puppet slot and choose Copy puppet, then right-click another slot
and choose Paste puppet. This includes the loaded hands in Front, Side and Back,
the source character's saved hand animation library, and that puppet slot's
Hand Hotkey Board assignments and shortcuts for every view. Keyframes, image
clips, size, position, rotation, mirror, pivots and saved joint locks are retained.

The destination board replaces its previous assignments, including blank cards.
Both hand On/Off shortcuts and saved-hand load/play shortcuts follow the copy.
The Global checkbox remains the application's existing shared preference.
Side animations retain their usual Left/Right mirroring.

Copied hands and every image or movie referenced by their animations have
independent local files. Editing a copied animation does not change its source.
Saved hand libraries are shared by the three slots within each character, so
copying a slot includes that character's saved animations, even unloaded ones.
Pasting within the same character adds independent copies to that library.
Puppet view pictures continue to reference their original selected files.

Missing hand media cancels the paste before the destination is replaced.
Clear puppet slot also clears that slot's board assignments and hand shortcuts;
saved library entries and files remain available. Other slots are unchanged.
An occupied destination still asks for confirmation before replacement.

## PREVIEW POSITION LOCK / KEYFRAME SELECTION (BUILD 103)

Lock preview position is beside Fit capture window. While enabled, left-dragging
the selected puppet body and right-dragging the desktop window cannot move them.
Dragging the body in the Studio preview is blocked too.
Hands can still be edited, but dragging a hand past an edge no longer pans the
desktop window. Minimize puppet and Restore puppet continue to work. Click
Unlock preview position to move it again. The lock is saved per puppet slot.
The lock controls mouse movement; it is separate from fixed capture size and
does not block deliberate Fit capture window operations or loading another slot.

On the blue-dot keyframe timeline, the first click selects and previews a key
without moving its time, even if the mouse moves while held. Click and hold the
already selected key again to drag it. Small pointer jitter does not retime it.
Clicking the empty rail still scrubs; time arrows and copy/paste still work.

## SIZE COUNTERS (BUILD 102)

Size sliders show a signed change from the original loaded size: 0 at the
starting width, +1 for one pixel wider, -1 for one pixel narrower. Dragging updates
the number too. Main puppet size now has one-step arrow buttons as well.

New keys added with Add / replace key and new image frames start at the shared
zero width, rather than inheriting the size of the previously displayed key.
Add the new key first, then adjust its size. Image aspect ratios are preserved.
Existing saved keys are not reset. Replacing an existing key, deliberate pose
edits and pasting a copied key keep their chosen sizes.

Hand Animation Studio and Live Hand Puppeteering share the same reference for
each hand asset, character, puppet slot and view. Selecting another keyframe or
clip does not reset zero, so equal numbers within that animation mean equal
widths. The reference is saved across reloads and restarts. Existing hands use
their loaded width when first opened in this version as their starting reference.
Different artwork can have different starting widths; equal offsets for different
artwork do not necessarily mean equal pixel widths. Live Hand Puppeteering also
shows the actual width in its existing Size information line.

Each local puppet slot and each host-assigned guest slot has its own saved size
reference. Rotation values remain angles in degrees. Counters only describe size;
they do not change how keyframes, hand attachment, scaling or undo work.

## IMPORT HANDS (BUILD 100)

Hand Animation Studio > Import hands (above Load saved) copies a saved hand
animation from another character into the current character and view.

1. Select the destination character, puppet slot and facing view.
2. Open Hand Animation Studio and select Left hand or Right hand.
3. Click Import hands. Expand the source character, then Front, Side (Left /
   Right), or Back. Choose a named animation and click Import.
   Import and Cancel stay in the bottom action row when resizing the window.
   Enter imports the selected animation; Escape cancels.
4. The imported animation is saved as a separate copy and loaded into the
   selected hand. Edit it in the Studio; pose edits save automatically. Change
   Animation name and click Save to rename it or save other changes.

Imports retain all keys, clip pictures and durations, loop, position, size,
rotation, mirror, visibility and pivot settings. Joint locks are included for
animations saved in build 99 or later. Sizes and positions retain their
proportions relative to the destination puppet, so they follow its scale.
Side animations continue to mirror between Left and Right.

Artwork and movie files referenced by the animation are copied into the current
character's managed studio-hands folder. Editing or deleting the imported preset
does not change the original character's animation or artwork. Repeated imports
get distinct names and media copies. Missing artwork cancels the import; restore
the missing files first. An animation must have at least one saved keyframe.

Saved libraries are grouped by character and view, shared by that character's
three puppet slots. Import loads into the currently selected slot; the copied
preset is also available from that character/view's Saved hands list.

## TRANSPARENT OBS OUTPUT (BUILD 98)

True transparent PNGs can preserve fine jewellery, feathers and soft edges.
The optional transparent output draws the puppet and its visible hands directly
onto a transparent canvas, without mixing their edges with the green background.
It includes facing, mouth, blink, fades and hand animation at approximately 15 fps.
The existing desktop puppet window and Window Capture remain unchanged.

Setup:
1. In Puppet Desk, use Fit capture window... to fit the puppet and visible hands.
   Leave enough extra space for the full range of hand animation.
2. Reopen Fit capture window... and choose Transparent OBS output... .
   For a guest, use Manage Guests > Fit guest capture window... instead.
3. Click Copy URL. In OBS Sources, add a Browser source. Leave Local file off,
   paste the URL, and enter the Width and Height shown in Puppet Desk.
4. Do NOT apply Chroma Key to this Browser source. Hide the old Window Capture
   when comparing the result so its green edges do not overlap the new output.
5. Keep Puppet Desk running. Close settings only closes the settings dialog.

The URL is local to this computer, needs no internet tunnel and starts again
when that puppet window opens. Each guest slot can have a separate output.
The canvas dimensions remain fixed across resizing and restarting. Movement
outside the canvas is clipped. To change the canvas, Stop transparent output,
fit the capture again and reopen Transparent OBS output; update the OBS URL and
dimensions. Stop transparent output also disables automatic restart.

The output cannot remove marks already painted into an image. JPG backgrounds
remain opaque. Large canvases and multiple outputs cost more CPU; fit the capture
closely while allowing room for movement. This is an optional output;
existing OBS Window Capture source selections are not renamed or replaced.

## LICENCE AGREEMENT / LICENCE STATUS

This update introduces installation licensing. Before registration, read the
agreement, tick its acceptance checkbox and select Accept and continue. Decline
and exit closes the updated app. Downloading an update alone does not accept it.
Puppet Desk is licensed, not sold. The agreement explains revocation and the
licensing data sent; it does not transfer ownership of your artwork.

Mode > Licence status shows the installation's licence number, status, service
address and last check result. Use Check now to retry. Text can be selected/copied
to identify the installation. Each Windows account/edition has its own record.
Licence data is separate from artwork/settings, under
%LOCALAPPDATA%\PuppetDesk-Licences\PuppetDesk.
First registration is required. New installations need
an owner-issued activation code. Existing installations that never used a code
must activate too; their licence numbers and labels are preserved.
After registration, a known active licence continues offline without a countdown.
Both editions check at startup (including updater relaunch) and when you select
Check now or Check again. Running apps also maintain an authenticated live status
connection; it retries after disconnection. A verified revocation disables puppet
control and requires exiting through the notice. A service outage preserves the last
verified status. A newly issued revocation cannot reach a disconnected computer.
A received revocation is saved locally and stops the updated app, including when
offline. Restoring access requires a verified server restoration. The notice has
normal Exit controls; artwork and settings are preserved. Earlier app versions
are not remotely changed by this update. This is not tamper-proof DRM.

BACK VIEW
Each character's three puppet profiles now have a single Back picture in View pictures.
Load the Back image, then use Puppet views > Back or its editable hotkey (default F9).
Left / Front / Right remain F6 / F7 / F8 by default. Key bindings use the same Global
option as the other views. Back uses one frame regardless of microphone or blinking;
automatic blinking is unavailable in Back view. Resize, position, undo/redo, copy/paste,
and saved profiles work as usual. Back starts with its own empty hand assignments and
library; Front and Side hands are retained when switching back. Back artwork and saved
hand animations are included in sharing. For Back view multiplayer, host and guest
must both use build 105 or later; old hosts do not understand Back view.

HOST GUEST RESIZE RECOVERY (1.7.2)
Hosting > Manage Guests: choose an assigned performer. The Guest puppet size slider now preserves the puppet's position while its capture canvas and hands expand, and keeps the artwork within the selected monitor's working area. The new Recenter selected puppet button is immediately beside the slider. Use it to bring a misplaced or off-screen guest back to the centre of the host's primary monitor without reconnecting or changing their saved size. The new position is saved for that host puppet slot.

Guest window location: Right-drag the assigned guest puppet window on the host desktop. Puppet Desk automatically remembers that position per host character and puppet slot, including on secondary monitors. Reassigning or reconnecting to the same slot restores its placement across host restarts. If the saved monitor is absent, the window opens on the primary monitor.

Host guest size: In Hosting > Manage Guests, select an assigned guest in Connected guests and drag Guest puppet size. The host’s output window, puppet, and both live hand layers resize together. The host remembers the size per character/puppet slot; guest settings and other performers are unaffected.

Multiplayer rejoin and artwork: Connect to Host remembers the last valid invitation. An internet room invitation expires when the host ends that room. New arrivals open Manage Guests. Assign the guest first, then click Trust this puppet for a verified guest. Rejoining restores the assigned slot without reopening the manager. Forget trusted puppet or Forget all trusted puppets revokes the assignment. Desktop identity is per Windows user, character and puppet slot; mobile identity is per browser storage origin. Older guests can still join manually. On updated Windows peers, Offer puppet artwork includes the active character’s saved Front and Side hand presets with referenced pictures and movies (64 MB per package). The host must approve imports. Share live hands still controls live performance.

MULTIPLAYER — SHARE LIVE HANDS (1.5.0)
Update both Windows PCs. Host: choose Mode > Host, open an internet room, then assign a puppet in Manage Guests. Guest: connect, open Connection > Share live hands, then use Live Hand Puppeteering as usual. Both hand layers travel with their current pictures, movement, size, rotation, pivot, mirror and visibility; movie frames and timeline image changes are included. The host sees them on that guest’s existing OBS puppet window. Connection > Stop sharing hands hides both layers. This shares the live performance, not editable preset files. Mobile Connect still controls facing, mouth and blink. Custom relays without hand support keep their existing controls.

Guest mouth source (development): In Hosting > Manage Guests, select the connected performer and click Use Discord mic. Keep the host’s Discord Desktop window visible and point at the outside edge of that caller’s avatar while they are quiet during the five-second countdown. Puppet Desk samples only that small on-screen area for the green speaking ring. If the caller moves in the list or the layout changes, bind it again. A covered ring closes the mouth. The guest keeps control of facing and blink. Use guest mic restores the existing input for this connection; the phone’s Start Mic button is unchanged. No Discord audio is captured or recorded.

Hosting — Manage Guests: While hosting, click Hosting · N guests → Manage Guests… to reopen the window. Connected guests shows all current connections and their assigned host character and puppet slot. Closing the window keeps the room and puppets running.

Hand Animation Studio: Copy hand copies the loaded hand in the selected slot. Change facing, choose the destination hand slot, and use Paste hand. The new preset has independent artwork, image clips and motion keys. Its name ends in L, R or Front. Delete saved hand opens the current view library with Play/Stop preview and a confirmation before removing an animation and its assigned hotkeys; original artwork stays on disk.

Hand Animation Studio uses a 25 fps editing timeline. Each arrow press steps 0.04 seconds, or moves the selected key by one frame. Front and side views have separate saved hands per character. Load and save a hand while facing Left or Right to use it on both sides; the opposite facing mirrors its artwork and movement. Existing saved hands remain in Front.

HAND ANIMATION STUDIO — PUBLIC 1.3.2 / BUILD 48 REVISION
Select a hand in the Studio. Left-drag it in the Studio preview or the actual puppet output window to move it. Shift+left-drag horizontally to rotate; Ctrl+left-drag horizontally to resize. When the Studio is editing, these changes save at the current time. An edit between keys adds a motion key. Playback and live puppeteering do not rewrite saved keys.
The full-width motion and image timelines share a time scale. Scroll the wheel over a timeline to zoom around the pointer; use the scrollbar below to pan. Click a blue key and press Ctrl+C, move the playhead and press Ctrl+V to paste. Pasting at an occupied time replaces that key.
In Live Hand Puppeteering, choosing a saved hand in either dropdown loads it immediately into that hand slot.

NEW IN 1.3.1 — CLEAR PUPPET SLOT / REPLACE EXISTING PUPPET / CONNECTION COLOURS
Copy puppet / Paste puppet: Right-click the source puppet button and choose Copy puppet. Then right-click the destination puppet button and choose Paste puppet. You can copy between any of the 18 slots (six characters, three puppets each). If the destination is occupied, even if it has only been renamed, “Replace existing puppet?” names the destination and defaults to No. Yes replaces it; No leaves it alone.

Clear puppet slot: Right-click the puppet button and choose Clear puppet slot. Check the character and puppet named in “Clear puppet slot?” before choosing Yes. The default is No. Confirming resets that slot's view and hand assignments, settings, name and OBS scene override. Other slots, original media and saved hand presets stay on disk.

The top row of Puppet Desk Controls is red while hosting and green while connected to a host as a client. Offline, connecting and Host · Ready use the default colour.

1. HOST — Mode > Host / Connection > Start Hosting…
   Choose Mode > Host, then Connection > Start Hosting… . On first use,
   Puppet Desk downloads its tunnel helper. Wait for Manage Guests to open.
   Click Copy invite and send the invitation privately to each performer.
   The ZIP download link installs nothing into the room: guests need the
   separate room invitation to connect. One host can accept three guests.

2. CLIENT — Connect to Host… / Offer puppet artwork…
   Select the character and puppet profile you want the host to see. Check
   that its Front and Right pictures are loaded on your PC.
   Leave Mode on Client. Click Connection > Connect to Host…, paste the
   invitation and connect. Choose Yes when asked to offer your artwork.
   If you skipped the prompt, use Connection > Offer puppet artwork… .
   The host must accept your offer before the pictures upload.

3. HOST — Manage Guests… / Import artwork and assign
   Open Connection > Manage Guests… . Select the connection marked
   Artwork offered. Guests appear by connection ID; having them join one
   at a time makes them easier to identify.
   Under Host artwork (saved character and puppet), choose the destination.
   Example: select Character 4 / Puppet 1, then click Import artwork and
   assign. Check the destination in the confirmation and click Yes.
   The host's names and slot numbers do not need to match the client's.

   This replaces the destination's view assignments, including empty
   ones. Use a spare slot if you want to keep its existing setup. Original
   files on disk and the destination's other settings are retained.
   After import, Puppet Desk assigns that slot to the guest and opens its
   puppet output window. The pictures stay on the host PC after disconnect
   or restart. Find the PNG copies under:
   %APPDATA%\PuppetDesk\character-4\received-artwork\puppet-1
   Each import has its own subfolder; the numbers follow your chosen slot.

   Already have the artwork? Select the guest and your existing puppet
   profile, then click Assign puppet instead. No download is necessary.

4. WHAT TRANSFERS / OBS WINDOW CAPTURE
   Artwork: Front and Right each have idle, talk, blink and talk-blink
   pictures. Left mirrors Right. View assignments are preserved even if
   filenames match. Back and saved hand animations are included too. Saved hand
   media supports PNG/JPG/JPEG images; unsupported attachments are rejected.
   The bundle limit is 64 MB, with 32 MB for view PNG data. Each picture must
   fit within 4096 pixels per side and 8 megapixels, with 32 megapixels
   total per view/hand image set. Live hand performance is shared separately
   through Connection > Share live hands.

   Live performance: facing, mouth and blink states go to the host. Use
   your normal voice call for sound. In OBS on the host PC, add a Window
   Capture for the guest's named puppet window. Keep the host's own
   capture. Ask the guest to turn Left, then Front, to check the assignment.

5. LOCAL ONLY — Copy puppet / Paste puppet
   Right-click a puppet name under a character and choose Copy puppet.
   Select the destination character, right-click its destination puppet
   name and choose Paste puppet. All six characters have three slots:
   for example, copy Character 1 / Puppet 3 into Character 4 / Puppet 1.

   This copies the puppet name, view assignments, both hand layers and
   their saved animations, position, size, rotation, joints, visibility,
   profile settings and OBS scene override. Hand media is copied locally;
   view pictures still refer to existing files. Build 104 also copies all
   animation image/movie files and the hand hotkey board (see above).
   Shared microphone preferences still apply. Pasting into an inactive
   slot does not put it on air. The clipboard lasts until the app closes.
   To duplicate an imported guest puppet, import it first, then use these
   commands on the host PC. Copy/Paste does not transfer hands over the network.

6. DISCONNECT / TROUBLESHOOTING
   Connected but no puppet window? The host must use Assign puppet or
   finish Import artwork and assign. Connecting alone opens no window.
   No artwork offer? Use compatible Build 48 apps on both PCs, start the room
   with Start Hosting…, load the guest's pictures and choose Offer puppet
   artwork… on the client. The custom relay option is for manual assignment.
   To leave, the guest chooses Connection > Disconnect. The host can close
   the room for everyone with Connection > End Show… . Starting a new room
   creates a new invite; the old invite will no longer work.


PUPPET DESK FOR WINDOWS
DETAILED USER GUIDE — 2 November 2026
Developed by Hate and LaMDA

This guide covers the development edition. It describes the current
controls and behaviour; it is not a promise of features planned for later.
Puppet Desk is an original desktop puppet application for Windows.

## CONTENTS

  1. Puppet Desk overview
  2. Install or Update Puppet Desk
  3. First-time setup
  4. PuppetDesk Controls and PuppetDesk Puppet
  5. Character 1-6 / Puppet 1-3 / Rename
  6. Align all puppets
  7. Puppet views / View pictures / Fade between views
  8. Select Puppet / Puppet size (arms scale with it)
  9. Hands — Load, Select, Hand off / Hand on, Clear, Size, Rotate, Mirror, Play / Pause, Reset hand pose
  10. Hand joints — Pin Left hand / Pin Right hand / Lock joint
  11. Microphone — Start Mic / Stop Mic / Voice threshold / Mouth hold (ms) / Blink automatically for selected view / All puppets
  12. Key bindings — Left / Front / Right / Global (also active in other applications)
  13. Undo (Ctrl+Z) / Redo (Ctrl+Y)
  14. Saved settings, artwork and backups
  15. Sharing Puppet Desk
  16. OBS Window Capture setup
  17. Copy view report / Troubleshooting
  18. Control reference and current limits
  19. OBS settings — Connection, character scenes and puppet scene overrides
  20. Update Puppet Desk / Rollback Puppet Desk
  21. Minimize puppet / Restore puppet
  22. Donate
  23. Hand Animation Studio
  24. Hand keyframes — automatic saving, timing, copy and paste
  25. Image-clip timeline — add, drag, stretch, split and replace
  26. Animation name / Save / Saved hands / Load saved / Undo keyframe
  27. Hands — Live Hand Puppeteering


## 1. Puppet Desk overview

Puppet Desk displays a character assembled from your pictures. Microphone
activity switches between idle and talking pictures. Optional automatic
blinking selects blink pictures. Buttons or assigned keys turn the character
Front, Left or Right.

Each puppet can have two independently positioned hand/arm layers. These
layers accept still pictures or movie clips. You can resize, rotate, mirror,
hide, and pin them. Once arranged, the hands follow the puppet when you move
or resize its body.

Six named character buttons each hold three named puppet setups: 18 total.
For example, Hate can have three outfits/poses, and Beavis has three separate
setups. Only the selected character and puppet setup is displayed.


## 2. Install or Update Puppet Desk

Download Install-Puppet-Desk.exe from the official GitHub release page (section 15). Close Puppet Desk before updating. Launch Puppet Desk when installation finishes. The public updater requires no GitHub account.


## 3. First-time setup

  1. Select Character 1, then Puppet 1. Right-click either button to rename it.
  2. Expand View pictures and load your Front and Right pictures.
  3. Select Front and set the Puppet size slider.
  4. Click Select Puppet, then left-drag the puppet in the preview to place it.
  5. Expand Microphone, click Start Mic, and tune Voice threshold and Mouth hold.
  6. Load hand pictures or movies in Hands, if wanted.
  7. Select each hand, position it, and adjust its size and rotation.
  8. Set and lock joints if you want a particular rotation pivot.
  9. Set up Puppets 2 and 3 in the same way.
 10. Close normally with X or Exit Puppet Desk to save the current setup.

An empty Front setup displays a simple built-in demo face. Loading your own
Front picture replaces that demo. Hands are optional.


## 4. PuppetDesk Controls and PuppetDesk Puppet

The controls window contains the buttons, image pickers and sliders. The
separate preview displays the puppet and hands on the desktop.

The top area stays above the scrolling controls:
  Undo | Redo | Align all puppets
  Character 1 | Character 2 | Character 3 | Character 4 | Character 5 | Character 6
  Puppet 1 | Puppet 2 | Puppet 3 for the selected character.

Right-click any character or puppet button and choose Rename. Enter a name
and press Enter/Save, or Escape/Cancel. Hover to see a long name in full.

Below that, the sections appear in this order:
  Puppet views
  Hands — Live Hand Puppeteering / Hand Animation Studio
  Microphone
  View pictures
  Key bindings
  Copy view report / Exit Puppet Desk / developer credit

Hand joints is inside Hand Animation Studio. Microphone, View pictures and Key bindings can collapse by
clicking their headings. Click again to expand. Collapsing a section hides
its controls; it does not disable its features. Collapse state is not currently
saved between launches.

Resize the controls window by dragging an edge, maximise it, or scroll to
reach lower sections. The preview follows normal window stacking, so an
active application such as OBS can cover it.

Sliders ignore the mouse wheel. Click or drag a slider deliberately to change
its value. The wheel no longer resizes hands over the preview either.


## 5. Character 1-6 / Puppet 1-3 / Rename

Click one of the six character buttons beneath Undo/Redo, then choose one
of its three puppet buttons. Active buttons are green. Character 1 always
opens on launch; each character remembers which of its three setups you last
selected. Right-click a character or puppet button, choose Rename, and type
up to 30 characters. Enter saves; Escape cancels. There are no permanent name
fields. Each character has separate pose names, artwork, settings and histories.

Each slot keeps its own:
  - Front and Right artwork selections.
  - Both hand/arm files, whether pictures or movies.
  - Puppet size, position and selected view.
  - Hand sizes, positions, rotations, mirrors and visibility.
  - Joint positions and locks.
  - Voice threshold, mouth hold and per-view blink settings.
  - Fade preference, view key assignments and Global preference.

Switching saves the outgoing setup and restores the incoming one. Their
microphone/playback states can also change when switching during a session.
After reopening the app, microphone and movies start stopped; use Start Mic
and Play as needed.

Names and setups are saved between launches. Existing three-puppet data is
imported into Character 1 automatically. The older files are retained. The
other five characters start with empty setups. Character 1 opens by default.

Each puppet has its own Undo/Redo history for the current session. Editing the
Pirate does not undo the Demon's edits when you return to the Demon.


## 6. Align all puppets

This button is immediately to the right of Redo. The SELECTED puppet is the
reference. Within the SELECTED CHARACTER, clicking it gives the other two slots the same puppet width and
screen position as that reference.

Example:
  Set Demon to a width of 400 and position him where you want him.
  Keep Demon selected and click Align all puppets.
  Pirate and Judge receive that width and position. Switching between them
  now uses the same placement without manually repositioning each character.

Attached hands move and scale proportionally with their own puppet. Their
relative placement, rotation, joint positions and locks are retained. The
button does not copy the Demon's pictures or hands onto the other puppets.

Alignment matches the image drawing origin and width. Different source-image
aspect ratios can produce different heights, and different empty margins in
your artwork can make the visible characters appear slightly offset. It does
not detect faces or automatically crop artwork to equal visible body sizes.

Changes are saved. To undo alignment for a particular affected puppet, switch
to that puppet and click Undo. Each affected slot has its own alignment edit;
the reference puppet is unchanged.


## 7. Puppet views / View pictures / Fade between views

The view buttons are ordered Left, Front, Right. Front is in the middle.
Left is a horizontal reflection of the Right artwork. There are no separate
Left image slots in this version.

In View pictures, load these four states for Front and again for Right:
  Idle:            Mouth closed, eyes open.
  Talking:         Mouth open, eyes open.
  Blink:           Mouth closed, eyes closed.
  Talk blink:      Mouth open, eyes closed.

The picker accepts PNG, JPG/JPEG, GIF and BMP. Puppet GIFs are treated as
pictures, not as an animated character system. Use matching canvas sizes and
character placement across states for stable visual changes. Repeated file
names in different folders are permitted; the program uses full file paths.

Click a picture button to choose or replace its file. Click the adjacent X
button to clear that slot. Clearing a slot does not delete its file from disk.
Hover over the displayed filename to see the full path.

When a state is missing, the program tries another available picture from the
same view. Left uses Right's available pictures, mirrored. Load at least one
Right picture before selecting Left or Right. A side view does not deliberately
borrow a Front picture as its missing-state fallback.

Fade between views is optional. Enabled: the newly selected view briefly
fades up to full opacity over about 300 milliseconds. Disabled: the switch is
immediate. It is not an animation that turns or morphs the body.

The status beside Fade identifies the active view and drawing slot. Hover
there to inspect the selected image path.


## 8. Select Puppet / Puppet size (arms scale with it)

Select Puppet chooses the body for dragging. Left-drag a visible part of the
preview to move the selected layer. Selection comes from the controls buttons,
so you can choose the body even when a hand overlaps it.

Right-drag moves the entire preview window, carrying its contents together.
When dragging a layer toward the left or top edge, the preview can reposition
itself to allow movement onto monitors left of or above the primary screen.

Puppet size sets the body image's drawing width, currently 150 to 1,000 pixels.
Its height follows the reference artwork's aspect ratio. This slider scales
both hands and their offsets from the body at the same time, including hidden
hands. Arrange the arms first, then resize the whole puppet as a group.

Moving the body also carries both hands. Selecting and moving a hand adjusts
that hand independently, unless its joint is locked.


## 9. Hands — Load, Select, Hand off / Hand on, Clear, Size, Rotate, Mirror, Play / Pause, Reset hand pose

Click Hand Animation Studio to access the hand controls and joints. See sections 23–27
for keyframes, image clips, saved presets and live puppeteering.

Left hand and Right hand are independent overlay slots. They can also hold
props such as a martini glass, gavel, or other artwork.

Load left hand / Load right hand:
  Choose PNG, JPG/JPEG, BMP, GIF or a movie. The movie filter includes MP4,
  WMV, AVI, MOV and M4V; playback depends on Windows codec support. Transparent
  PNGs preserve their transparency. GIFs are loaded as still hand images.

  Initial loading into an empty layer shows the hand. Reloading preserves its existing Off state. A first-time load,
  very tiny hand, or hand detected outside the preview/screens is repositioned
  beside the puppet at a useful size. Replacing an already visible hand usually
  keeps its pose. A file with saved keyframes starts at its first saved key.
  Automatic loading of saved profiles restores the saved profile pose.

Select Left hand / Select Right hand:
  Choose which hand responds to left-dragging in the preview.

Hand off / Hand on:
  The button describes its NEXT action. Hand off means the hand is currently
  shown; click to hide it. Hand on means it is hidden; click to show it.
  This stops keyframe playback and restores the normal pose, then hides or
  shows the hand. It retains the file and does not pause a playing movie.

Clear:
  Removes the loaded hand file from the slot without deleting it from disk.
  It does not serve as a pose reset. Undo can restore the selection if its
  original file is still available.

Size:
  Resizes this hand independently while retaining its aspect ratio. The
  slider normally spans 1 to 10,000 pixels; group scaling may extend it.
  The chosen pivot stays in place during independent resizing.

Rotate:
  Turns the hand from -180 to +180 degrees around its pivot. A new/reset
  hand uses its centre until you choose a different joint.

Mirror:
  Flips the hand picture or movie horizontally. Each hand has its own switch.
  This is separate from the Left body view mirroring the Right body artwork.

Play / Pause:
  Available for movie hands once the movie opens. Play runs the clip, Pause
  stops at the current point, and a playing clip loops at its end. Movie audio
  is muted. This button is disabled for still pictures.

Reset hand pose:
  Places the hand beside the puppet at roughly half the puppet's width,
  resets rotation to zero and the pivot to its centre, unlocks the joint,
  preserves its On/Off state, and selects it. The file and Mirror setting are retained.
  This action can be undone. Use it when a hand is lost, tiny or badly placed.

Movie transparency:
  The program removes vivid green pixels from movie frames. This is a fixed
  green-key operation, not an adjustable keying panel. Green objects within
  the clip can also be affected. Ordinary image backgrounds are not processed
  by that movie keyer. A JPG has no alpha transparency; use a transparent PNG
  for a clean still-image cutout.

Hands render above the body. The right-hand layer renders above the left-hand
layer where they overlap. Selecting a layer does not change that drawing order.


## 10. Hand joints — Pin Left hand / Pin Right hand / Lock joint

Use a joint to make an arm rotate around an elbow, wrist or another point.

  1. Load and position the hand.
  2. Expand Hand joints.
  3. Unlock that hand if necessary.
  4. Click Pin left hand or Pin right hand.
  5. With the cross cursor, click the intended joint on the hand in the preview.
  6. Adjust Rotate to check the movement.
  7. Enable Lock joint when satisfied, then collapse Hand joints if desired.

Choosing a pivot preserves the hand's current visible placement. Rotation and
independent resizing then use that pivot. Clicking the pin button again cancels
picking; choosing a layer also cancels it.

Lock joint prevents repinning and dragging that hand independently. It still
allows rotation and resizing. Moving/scaling the whole puppet carries locked
hands with it. Unlock the joint when you want to reposition the arm.

This is one pivot per hand layer. It does not bend a single picture into a
multi-joint skeleton, track a face, or automatically reposition arms for each
view. Front, shared Left/Right (Side), and Back keep separate hand setups.
Side artwork and animations mirror when switching between Left and Right.


## 11. Microphone — Start Mic / Stop Mic / Voice threshold / Mouth hold (ms) / Blink automatically for selected view / All puppets

All puppets (share microphone across all characters):
  Check this to use the current Voice threshold and Mouth hold for all six
  characters and all three profiles within each character (18 setups).
  Adjusting either slider changes the shared tuning. Switching characters or
  profiles keeps the mic's current running state while sharing is enabled.
  Uncheck to tune each profile independently again; each starts from the last
  shared values. This option and shared values are saved between launches.
  The app still starts with the microphone stopped after reopening.
  Blink preferences remain specific to each view/profile.


Choose Microphone input in the Microphone section, then click Start Mic.
Refresh lists newly connected devices. Windows default input follows the Windows
default when capture starts. Stop Mic stops capture.

Voice threshold:
  Sets how loud the input must be to trigger talking. Lower values react to
  quieter sounds. Raise it if room noise triggers the mouth. Speak normally
  while watching the green live level and adjust until speech opens the mouth
  while background noise does not.

Mouth hold:
  Keeps the mouth open briefly after the last above-threshold input. Range:
  0 to 500 milliseconds. Increasing it helps bridge tiny gaps between syllables;
  decreasing it makes closing more immediate. Zero can prevent visible talking
  because the hold interval has no duration; start above zero when tuning.

Both sliders display live microphone activity in green. The hold slider's
value is a duration, not another loudness threshold. A separate level bar is
also shown beside Start/Stop Mic. These are relative indicators, not calibrated
sound-pressure or decibel meters.

Blink automatically for selected view:
  Enables periodic blinking for the current Front, Left or Right view. Blinks
  last about 140 milliseconds, with random intervals of 2.5 to 6.5 seconds. Each
  view remembers its own preference. Blink still works while the mic is off.
  If an appropriate blink picture is missing, the same-view fallback applies.
  While silent, a blink uses Blink; while talking, it uses Talk blink.
  Voice above the threshold selects Talking; after Mouth hold expires it
  returns to Idle. This swaps your supplied pictures; it does not animate
  eyes or mouths inside one picture.

After launching the app, click Start Mic. Changing puppet slots restores that
slot's tuning and can change whether the microphone is running in that session.


## 12. Key bindings — Left / Front / Right / Global (also active in other applications)

Default view keys:
  F6 = Left
  F7 = Front
  F8 = Right

To change one, click its field and press your preferred key. Ordinary letters
and numbers are allowed; modifiers are optional. You can also use combinations
such as Ctrl+Alt+1. Click elsewhere when finished. Backspace or Delete clears
the assignment. Duplicate view assignments are rejected.

Global unchecked:
  View keys act only while Puppet Desk Controls is the active window. Merely
  leaving the controls open behind Firefox is not enough. They do not operate
  the puppet while another application, or the separate preview, is active.

Global checked:
  View keys can operate while Firefox, OBS or another application is active.
  A globally reserved plain letter also acts as a puppet key when you type in
  another application. Choose keys with that behaviour in mind.

Bindings are temporarily released while you edit key fields or puppet names.
If Windows cannot reserve a binding, its field can show "in use". Choose a
free key or combination. Ctrl+Z, Ctrl+Y and Ctrl+Shift+Z are reserved for history.
These view bindings and Global preference are stored per puppet slot.
Global view hotkeys and shared microphone settings are separate options.

For a mouse with programmable buttons, assign the matching keyboard keystroke
in your mouse's software. Puppet Desk receives that keystroke as a view command.
Hand bindings are configured separately in Hand Hotkey Board. Character/puppet selection has no dedicated key binding.


## 13. Undo (Ctrl+Z) / Redo (Ctrl+Y)

Undo and Redo stay at the top of the controls.
  Ctrl+Z         Undo
  Ctrl+Y         Redo
  Ctrl+Shift+Z   Redo

These editing shortcuts work with the controls or preview active. They are
not system-wide Undo commands. When editing a name text field, normal text
editing takes priority; key-binding fields capture input for assignment.

History covers completed setup changes such as moving the puppet/window,
scaling, rotating, moving or pinning hands, changing visibility or mirrors,
selecting/clearing artwork, and changing tuning/settings or playback state.
A continuous mouse drag is normally one completed edit.

Each puppet keeps up to 100 previous edits for the current session. A new
edit after Undo clears that puppet's Redo history. History is not retained
when the app closes. Names, section expansion and selecting which layer to
work with are not puppet-pose history items. Undo does not seek a movie back
to an earlier timestamp or recover files deleted from the hard drive.

After Align all puppets, switch to each affected puppet to undo its alignment.


## 14. Saved settings, artwork and backups

Puppet Desk stores settings separately from the EXE in:
  %APPDATA%\PuppetDesk

To open the folder:
  1. Press Windows key + R.
  2. Paste %APPDATA%\PuppetDesk
  3. Press Enter.

Files there include:
  characters.txt  Character/profile names, selected poses, and shared mic options.
  character-1 through character-6: folders, each containing puppet-1.txt,
                  puppet-2.txt and puppet-3.txt for that character.
  Root puppet-1.txt / puppet-2.txt / puppet-3.txt and puppets.txt may remain
                  from the earlier version; those are migration sources.
  settings.txt  Possible older single-puppet file retained from earlier builds.

Several actions save immediately, including loading/clearing files, changing
slots, alignment and leaving name fields. Close normally with X or Exit Puppet
Desk to save the latest adjustments. A forced process termination can lose
changes made since the last save.

Manually selected media normally stays in its original folders. Guest artwork imports and hand media duplicated by Paste puppet have their own saved copies. Settings reference the assigned files. Renaming or moving a selected file can
prevent it loading next time; use its picker to select the new location.

To back up a setup, close the app, copy the settings folder, and separately
back up the artwork/movie files. Restoring to another PC may require reselecting
files because the original folder paths differ.

Different downloaded EXEs reuse this same settings folder. Deleting old build
folders does not create or remove separate installed versions. Do not delete
the settings folder unless you intend to remove your saved configurations.
Avoid running multiple copies at once because they write to the same files.


## 15. Sharing Puppet Desk

Share Puppet Desk using its official GitHub page:
https://github.com/anonimations696/Puppet-Desk

Only trust Puppet Desk downloads and updates from this original repository and
its Releases page. Do not trust download links, mirrors or copies hosted elsewhere,
even if they use the Puppet Desk name or logo. Share the official link above.


## 16. OBS Window Capture setup

Choose the separate PuppetDesk Puppet preview as the window source for your
scene, rather than the controls window. If the capture displays a green
background, apply a green Chroma Key filter to that source in OBS. Exact
capture results depend on OBS capture settings and the Windows environment.

Puppet Desk does not provide its own virtual camera, recording timeline or
finished-video export. OBS handles your scene composition, recording or
virtual-camera output. Puppet Desk supplies the animated visual.

Microphone activity drives the mouth. Computer or browser audio is not
intentionally used as the input; routing it into your recording microphone
through another program can make it trigger talking.


## 17. Copy view report / Troubleshooting

Hand is missing:
  - If the button says Hand on, click it to show that hand.
  - Check the slot has a filename.
  - Select that hand and use Reset hand pose.
  - Reload its file if missing, then use Hand on to show it.
  - Check whether an opaque right-hand picture is covering the left hand.
  - A still image's Play button being disabled is normal.
  - If the problem persists, provide the exact image and a diagnostic report.

Hand will not move independently:
  - Select the correct layer.
  - Unlock its joint. A locked joint deliberately prevents hand dragging.
  - Finish or cancel pin-picking mode before attempting a normal drag.

Hand shows a solid background:
  - Verify that the source is a transparent PNG if you need a cutout.
  - A JPG's background is part of the picture.
  - Movie green keying applies to movie frames, not arbitrary still backgrounds.

Body changes appear to jump or flip:
  - Confirm each loaded state actually faces the intended direction.
  - Left is always a mirror of Right in this version.
  - Check alignment and empty margins within the different source images.
  - Copy the view report to identify which path is being drawn.

Mouth does not respond:
  - Start Mic and check the live level.
  - Confirm Windows' default recording microphone.
  - Lower Voice threshold and set Mouth hold above zero.
  - Verify a talking picture is loaded and visibly differs from idle.

Movie will not play:
  - Allow it time to open before using Play.
  - Read any decoder error shown by the app.
  - File extension alone does not guarantee Windows can decode the codec.

Hotkey does not respond:
  - With Global off, activate the controls window.
  - Click away from a key field or name field after editing.
  - Check for "in use" and try a different binding.
  - Remember that each puppet has its own assignments.

Build fails:
  - Close the existing Puppet Desk.exe before rebuilding it.
  - Extract the ZIP fully and keep the source/icon beside the batch file.
  - Copy the full compiler error text if further help is needed.

Old blue-border icon still appears:
  - Check you rebuilt and opened the current EXE.
  - Windows may retain an old small icon for an existing path/shortcut.
  - Recreate an old shortcut or taskbar pin for the current EXE if needed.

Copy view report:
  This button copies diagnostic text to the clipboard. It includes the active
  view, drawing slots, loaded artwork paths, blink/fade state, hand paths,
  visibility, dimensions, positions, rotation and pivots, plus recent frame
  changes. Paste it when requesting troubleshooting. It includes full local
  paths, so inspect it before posting publicly. It does not upload itself.


## 18. Control reference and current limits

Current limits:
  - Six characters, each with three setups; one displayed puppet at a time.
  - Two hand/prop layers per puppet.
  - Front and Right artwork plus one Back image; Left mirrors Right.
  - Separate Front, shared Side and Back hand setups per puppet.
  - One pivot per hand; no automatic skeletal bending or face tracking.
  - GIFs are still pictures in this workflow.
  - Video support depends on Windows codecs.
  - No built-in project packaging, movie trimming/speed editing, virtual camera or video export.
  - Windows behaviour must be checked on the recipient's actual PC; source
    syntax checks alone do not verify capture, drivers or movie decoding.

Quick reference:
  Left drag           Move the selected puppet/hand layer.
  Right drag          Move the whole preview window.
  Puppet size         Scale the puppet and both attached hands together.
  Hand Size           Scale that hand independently around its pivot.
  Hand Rotate         Rotate that hand around its pivot.
  Hand off/on         Hide/show without clearing its file.
  Clear               Remove a slot's file selection, not the disk file.
  Reset hand pose     Recover a hand beside the puppet; reset pivot/rotation.
  Pin hand            Choose a rotation joint by clicking the preview.
  Lock joint          Prevent independent dragging and repinning.
  Align all puppets   Match other slots to the active body's width/location.
  Ctrl+Z              Undo in the current puppet's session history.
  Ctrl+Y              Redo (Ctrl+Shift+Z also works).
  F6 / F7 / F8        Default Left / Front / Right view keys.
  X / Exit            Close and save.

Developed by Hate and LaMDA.


## 19. OBS settings — Connection, character scenes and puppet scene overrides

Right-click any of the six character buttons, or one of the three puppet
profile buttons, and choose OBS settings. Rename remains in the same menu.
Opening this menu or dialog does not select that character or change the
live OBS scene.

Requires .NET Framework 4.5 or newer (Windows 11 includes a newer version).

First-time connection (OBS 28 or newer, WebSocket v5):
  1. In OBS, open Tools > WebSocket Server Settings and enable the server.
  2. In Puppet Desk, right-click a character > OBS settings.
  3. Leave Host at 127.0.0.1 when OBS runs on this same PC. Enter the port
     and password shown in OBS (the usual port is 4455).
  4. Click Test connection / refresh scenes. This fetches scenes from the
     current OBS scene collection and reports connection errors in the dialog.
  5. Tick Enable automatic OBS scene switching. This is one global switch.
  6. Choose Use the scene selected below, then select a scene from the list.
     You can also type its exact name, including spaces and capitalisation.
  7. Save, then click that character button to apply its scene.

Character scenes:
  Assign Vader to your Vader scene and Hate to your office scene, for example.
  Each character's three puppet profiles inherit that character's assignment
  by default. Front/Left/Right view changes do not change OBS scenes.
  Do not change the OBS scene leaves OBS on whatever scene it already has.

Optional profile overrides:
  Right-click a Puppet 1/2/3 button within the selected character.
  Use this character's scene: inherit the parent character's assignment.
  Use the scene selected below: this profile uses its own assigned scene.
  Do not change the OBS scene: this profile leaves OBS untouched, even when
  its parent character has an assigned scene.
  A character remembers its last puppet profile, so that profile's override
  also applies when you return to the character.

Operation:
  - Click a character or puppet profile to load it and request its scene.
  - Clicking the already-selected button retries the scene request. This is
    useful after starting OBS later or after restoring a lost connection.
  - Saving settings or starting Puppet Desk does not switch live output by
    itself. Click a character/profile when you are ready.
  - The request changes OBS's PROGRAM (live/output) scene, including when
    Studio Mode is on. It is not limited to Studio Mode's preview pane.
  - Requests run asynchronously with a five-second timeout; missing OBS,
    a wrong password, or a missing scene does not freeze puppet controls.
  - Rapid button changes cancel older pending requests in favour of the
    newest choice. A request already received by OBS may briefly take effect.
  - Reopen OBS settings to see the last switch result or test the connection.
  - This uses short connections for each operation. Connected successfully
    describes the completed test; it is not a permanent online indicator.
  - OBS settings are saved separately and are not part of Undo/Redo.
  - Changes to host, port, password, or the enable checkbox affect all
    characters. Scene choices belong to the button you right-clicked.
  - If you rename a scene in OBS or switch scene collections, refresh the
    list and update the saved scene assignment in Puppet Desk.

Set up your backdrop scenes in OBS first and include the PuppetDesk Puppet
capture in each appropriate scene. Puppet Desk changes scenes; it does not
create backdrops, sources, or scene collections. No Python or additional OBS
plugin is required for this connection on OBS 28 and newer.

OBS settings live in %APPDATA%\PuppetDesk\obs.txt. The password is protected
for your Windows user account rather than embedded in the EXE. Moving this
settings file to another Windows account can require re-entering the password.
The distributed ZIP contains no personal OBS settings or passwords.


## 20. Update Puppet Desk / Rollback Puppet Desk

Close Puppet Desk and run Update Puppet Desk. It installs the latest verified public release from GitHub. The managed installation retains the previous version for rollback; use its rollback command if required. Your saved settings are retained.


## 21. Minimize puppet / Restore puppet

Use Minimize puppet under Puppet views to temporarily get the puppet off your
desktop. The same button changes to Restore puppet and brings it back.
OBS Window Capture may freeze or go blank while the puppet is minimized;
this is expected. Restore resumes normal drawing with the current character,
profile, view, hands and size. Existing dragging/resizing behaviour is retained.
The app keeps normal window coordinates separately from Windows' minimized
coordinates, so minimize/restore does not change saved placement or alignments.
Character/profile changes while minimized load normally and appear on restore.

TRANSPARENT CAPTURE
The current optional Transparent OBS output is available through Fit capture window.
Use its Browser source URL without Chroma Key to preserve PNG alpha edges.
Existing Window Capture sources continue to work.


## 22. Donate

Click Donate at the top of Puppet Desk Controls to open the support dialog.
It explains how to support future Puppet Desk projects, including Puppet Desk
Audio Bridge, and links to https://x.com/DemonSir696 in your default browser.
X Money instructions apply when that feature is available to your X account.
Review the recipient and payment details in X before sending. Puppet Desk does
not collect payment details or process donations. Close dismisses the dialog.


## 23. Hand Animation Studio

Click Hand Animation Studio in the main controls to create and edit hand animations. It replaces the former Open Hands window editor. The Studio contains both hand slots, joints, blue motion keyframes, an image-clip timeline and a preview of the puppet with its hands.

Use the Studio when making animations; use Hands — Live Hand Puppeteering when performing with saved animations. Both windows are independent: click a window to bring it forward. Their X buttons hide them without closing Puppet Desk or stopping an animation. Use the playback controls to stop it.

The output window is still named PuppetDesk Puppet, and the main controls show build 106. Keep OBS Window Capture pointed at PuppetDesk Puppet. The Studio and live hand windows are tool windows excluded from normal OBS capture matching.

Left hand / Right hand / Load Left hand / Load Right hand

Choose the slot in the animation dropdown or with Select Left hand / Select Right hand. Load a PNG, JPG, BMP, GIF still image or a movie supported by Windows. The two hand slots play independently. They are separate layers, not automatically mirrored copies.

Use Size, Rotate and Mirror to match the artwork to your puppet. Size arrows change the width by one pixel; rotation arrows change the angle by one degree. Hold the left mouse button on an arrow to repeat the adjustment. Mouse-wheel scrolling does not adjust these sliders.

Match size from Left copies the left hand's width to the right hand; Match size from Right copies the right hand's width to the left. Each hand retains its own image proportions.

Preview / Hand joints

The embedded preview shows the puppet and both hands. Select the layer to manipulate, then hold the left mouse button and drag in the preview. The Studio preview moves the selected layer.

Use Pin left hand / Pin right hand to pick a rotation pivot on that hand. Rotation then works around that point. Lock joint prevents independent dragging and repinning; unlock it to reposition the hand. Collapse Hand joints once configured. Hands and their saved motion are relative to the puppet, so they follow its position and scale.

Create an animation: facepalm example

1. Load the facepalm hand, select it and set Time (seconds) to 0.00.
2. Position, resize and rotate it for the start of the gesture. Click Add / replace key.
3. Set the time to 1.00, move the hand to the forehead and click Add / replace key.
4. Copy that key and paste it later to hold the pose. Paste a copy of the first key later still to return to the starting pose.
5. Enter an Animation name, click Save, then Play animation.

## 24. Hand keyframes — automatic saving, timing, copy and paste

Add / replace key / Update frame pose

Add / replace key captures position, size, rotation, pivot, mirror and visibility at the displayed time. A blue circle marks the key. At an occupied time it replaces that key. Update frame pose also captures the current pose at the displayed time.

Position, size and rotation interpolate between keys. Mirror and visibility switch at key times. A still-image clip can hold a pose over its duration; use multiple motion keys to animate movement.

Automatic keyframe saving

Select an existing blue keyframe and change the hand's position in the Studio preview, size, rotation or mirror setting. Those edits save automatically: you do not need to press Add / replace key again. Preview dragging saves when you release the mouse.

At an exact existing key time, pose adjustments can also update that key. Editing the hand between keys adds a motion key at the playhead. Scrubbing, playback and live puppeteering do not automatically rewrite the animation.

Blue keyframe circles

Click a blue circle once to select and preview it. Click and hold the already-selected circle, then drag it left or right to retime it; release to save. Keys stop before neighbouring keys to avoid overwriting them accidentally. Selected dots remain selected while using the time arrows or supported pose controls.

Time arrows / Time (seconds) / Preview time

With a blue dot selected, the time arrows move that key by one frame (0.04 seconds at 25 fps) and save its timing. Without a selected dot, they rewind or advance the preview time. Hold an arrow to repeat.

The orange playhead shows the current time. Click or drag empty motion-timeline space to scrub. Entering a value in Time (seconds) chooses the time; click Preview time to apply the animation there. The timeline supports up to 120 seconds.

Copy keyframe / Paste keyframe

Right-click a blue dot and choose Copy keyframe. Right-click the motion timeline at the desired time and choose Paste keyframe. The copied pose is saved at that time. Copying makes a snapshot, so later edits to the original do not change the copy.

At an occupied time the option says Paste keyframe (replace here). Copy once and paste repeatedly to create holds or repeated poses. The clipboard copy lasts for the app session.

Delete key / Clear keys

Select a dot and use Delete key to remove it. Clear keys asks before clearing the animation. Neither deletes the original artwork. See Undo keyframe / Redo keyframe below.

## 25. Image-clip timeline — add, drag, stretch, split and replace

The thumbnail strip controls which still image is displayed and for how long. The blue-dot timeline controls movement. Use them together for an open hand changing into a clenched fist while the arm moves.

Add image frame / drag and drop

Use Add image frame to browse for an image, or drag an image file from Windows into empty image-timeline space at the desired time. Adding an image frame creates a pose key and a timed image clip. PNG, JPG/JPEG, BMP and GIF still images are supported.

The file picker remains available; drag and drop is an additional option.

Stretch / trim / move a clip

Select a thumbnail clip. Drag its left or right edge to shorten or extend the image's displayed duration. Drag the clip body left or right to move it. Neighbouring clips limit movement and trimming so clips do not overlap.

The image strip and blue keys are separate: moving or trimming an image clip does not retime the motion keys. Gaps in the image sequence hide the hand during those gaps.

Cut / Delete clip

Place the orange playhead inside a clip and click Cut. This makes two image segments without changing the existing motion keys. Select a clip and click Delete clip to remove that segment.

Replace an image by dropping onto a clip

Drop one image file directly onto an existing clip to replace its picture. This preserves that clip's timing and the animation's position, size and rotation. You can split a clip, then replace just one segment—for example, an open hand becoming a fist. The same drop-to-replace action works on a blue key or a thumbnail in View details.

Movie files and current editing limits

Movie files still work as hand layers, and keyframes can animate their position, size and rotation. The hand's movie Play / Pause controls video playback separately from Play animation.

The thumbnail clip editor edits still-image durations. It does not trim movie footage, change video playback speed, stretch video or export a rendered video. GIF files are treated as still images. Movie decoding depends on the codecs available in Windows.

View details

Click View details to open the keyframe information and image list in a separate window. Close it with X when finished; the Studio stays open.

## 26. Animation name / Save / Saved hands / Load saved / Undo keyframe

Saving and character-specific hand libraries

Enter an Animation name, then click Save. Click Save after changing the name or Loop preference. Adding, replacing, deleting, pasting and retiming keys, editing image clips and adjusting an existing key's pose save automatically.

Each of the six characters has its own saved hand library. The three puppet profiles within that character share its library, while each profile retains its own loaded hand slots and setup. A hand saved for Agent Hate does not appear in Vader's library.

There is one saved animation per full hand-file path within each character. Different files—even identically named files in different folders—can have separate presets. Using the same file in another character gives that character its own preset. Renaming an animation changes its label; it does not create a second preset for the same file.

Choose a preset in Saved hands and click Load saved. The artwork and animation load into the selected hand slot at its first saved pose. Playback does not begin automatically. Save a facepalm, load and save a different martini hand, then reload either gesture whenever needed.

Play animation / Pause / Stop / restore / Loop

Play animation plays or resumes the saved gesture. Pause holds the current pose. A non-looping gesture holds its final pose if the resting hand was On, or hides again if it was Off; Loop repeats it. Stop / restore returns to the pose from before preview/playback. Switching character or puppet profile stops its animations.

Undo keyframe / Redo keyframe

The Studio's Undo keyframe and Redo keyframe buttons reverse and restore saved animation edits, including dropped/replaced pictures, added or deleted keys, timing changes, clip splits/trims and automatically saved pose changes.

Use Ctrl+Z to undo and Ctrl+Y or Ctrl+Shift+Z to redo while the Studio is active. Animation history is separate from the main controls' puppet setup history. It is session history, not a permanent version archive; up to 100 animation edits are retained per hand/character during the session.

Saved animation files and older presets

Hand presets are saved under %APPDATA%\PuppetDesk\hand-animations\character-1 through character-6. Updates preserve these settings. Existing legacy presets are copied into a character's library when their hand file is loaded; the legacy copy is retained.

Back up the hand-animations folder and the original image/movie files. Presets store file paths, not embedded artwork. Moving or renaming artwork can break the association. Import hands copies saved local animations from other characters and views; it is not a portable export package. Public and development settings remain separate.

## 27. Hands — Live Hand Puppeteering

Click Live Hand Puppeteering in the main controls. This opens the performance window for using saved hands without keeping the Studio open. Its header identifies the active character and puppet profile.

Load saved / Load file...

Each hand has a dropdown listing the active character's saved animations. Pick one to load it immediately. Use Load file... to choose artwork directly. Changing character refreshes the libraries to that character's hands.

Select left hand / Select right hand / drag in the preview

Use the selection buttons or click a visible hand in the preview. Hold the left mouse button and move it to puppet the hand in real time. Dragging pauses that hand's keyframe playback. Unlock its joint in the Studio if you need to move a locked hand.

Live dragging changes the performance pose; it does not overwrite the saved keyframes. The selected hand is highlighted in the preview.

Play / Pause / Stop

Each hand has independent playback controls for its saved keyframe animation. These are separate from a movie file's own playback controls.

Reset to original position

This stops the hand's keyframe animation and restores the original pose remembered for that loaded hand in the current character/profile. Loading a saved animation establishes its starting pose for reset. Use it to recover after moving a hand during a performance.

Hand off / Hand on / Size / Rotate / Mirror

The visibility button says what clicking it will do: Hand off hides a visible hand; Hand on shows it. Changing selection does not hide the other hand.

Adjust size, rotation and mirroring independently for either hand. The size and rotation arrows support press-and-hold repetition. Live adjustments do not rewrite saved animation keys.

Open Hand Animation Studio / window behaviour / hotkeys

Click Open Hand Animation Studio when you need to edit or create a saved animation. Close either hand window with X to hide it; playback can continue.

Click the main controls, Studio or live window to bring that window forward. With Global (also active in other applications) checked, the assigned Left / Front / Right hotkeys remain active while either hand window is active. With Global off, view hotkeys are restricted to the main controls.

Opening an internet room: Start Hosting opens an animated status window with elapsed time. Cancel or close it to stop opening the room. When connected, the same window displays Manage Guests and the invitation.


Guest-controlled OBS movement (1.8.0)

Both Windows performers use an updated Puppet Desk. Each PC talks only to its own OBS. In OBS > Tools > WebSocket Server Settings enable the server. In Puppet Desk right-click a character name, open OBS settings and save the local port and password (default port 4455). Automatic scene switching is optional. Use an OBS version that reports scene UUIDs. There is no stream key to exchange and no need to start streaming or recording.

Host: Place the guest's Window Capture in the desired scene. Open Hosting > Manage Guests, select the connected guest, then Guest OBS movement. Choose the local scene and its Window Capture, click Allow guest movement, then Done. This works at join time or later, and you can reopen it at any time to revoke movement or reset to the starting position. A scene item can belong to one guest at a time. Choose the item in the actual scene containing it; moving an item inside a nested scene affects all uses of that nested scene.

Client: Join using the normal invitation. In Connection > Follow OBS puppet, choose the local scene and Window Capture, click Follow selected capture, then Done. Drag that capture in the OBS preview. Movement is relative to the starting positions and proportional to canvas size. Stop following ends client tracking. A clean image from the host can be a locked background guide; no image or live preview is required. Guest movement changes only the host scene item's X/Y, never its crop, scale, rotation, layer order or desktop window.

After an OBS interruption the first sample establishes a new baseline. After a room disconnect the position stays put; reconnect and select the capture again, and have the host grant permission again. Older rooms may still support performance controls without offering movement. A custom relay must run the updated room code.

Connected guests: Each row starts with the guest connection ID. After assignment, the same row shows the host’s character and puppet slot names beside that ID. Select that row to manage its OBS movement permissions.

Android and Discord: Open Mobile Connect using the host’s Copy phone link. If automatic mouth movement stalls, Retry mic requests a fresh microphone stream and may interrupt Discord. To leave the microphone to Discord, select Use touch mouth and hold Hold to open mouth while speaking. Release to close. Start Mic returns to voice activation. Facing and room controls work in either mode.

Mobile pictures: Use Copy phone link from the host and open it in the same regular browser on the same phone. Assigned pictures show thumbnails, filenames and save status. Pictures are saved for that room address in browser storage. A new temporary room address cannot read the previous address’s pictures; select them again when needed. Private browsing, clearing site data and switching browsers can remove or isolate stored pictures.



## PUPPET DESK 1.8.4 — SHARING, TRUSTED RETURNS AND CAPTURE WINDOWS

Artwork sharing security
The host accepts puppet pictures as PNG image data, checks dimensions and decodes
and rewrites each picture. Saved hand media shared over multiplayer is limited to
PNG, JPG and JPEG source images, converted to PNG for transfer. Movie-file, GIF
and BMP attachments cannot be transferred as saved hand media. A package containing
unsupported saved media is rejected with an explanation; it is not silently omitted.
Movie hands may still be used locally or shared through Share live hands, which
sends bounded rendered PNG frames rather than the original movie file.

Saved animation presets contain validated pose/timing settings and references to
included images. Guest filenames and filesystem paths cannot choose host save
locations. Received assets use host-generated filenames inside received-artwork.
Limits: 64 MB total bundle, 32 MB view pictures, 4096 pixels per image dimension,
8,388,608 pixels per image, and 33,554,432 pixels total in each view/hand image set.
At most 512 presets, 2048 media files, 1000 keys and 1000 clips per preset are
accepted; metadata is limited to 2 MB. Live frames are limited to 384 x 384 and
96 KB each. Room traffic has per-connection message/byte limits; artwork offers
are limited to three attempts per minute per connection. These checks reduce
risk; they are not an antivirus guarantee. Keep Windows and Puppet Desk updated.

Trust this puppet
In Hosting > Manage Guests, assign a puppet, then click Trust this puppet.
A returning desktop guest proving the same identity is automatically assigned the
saved host slot, including its saved size and desktop location. Importing updated
artwork from that trusted guest preserves trust. Reassigning a trusted guest
updates the remembered slot. Clearing/replacing a slot removes its old trust;
a different guest importing into it does not inherit that trust. An occupied or
unavailable slot still requires host attention rather than displacing a guest.
Forget trusted puppet and Forget all trusted puppets revoke future automatic
assignment. Desktop identities depend on the client's Windows account and selected
character/puppet slot. Mobile guests currently do not provide this desktop return
identity and require assignment on reconnect.

Fit capture window
Open Puppet views > Fit capture window, choose extra padding in pixels, and click
Fit capture window. It fits around the puppet image canvas and currently visible
hands across the available puppet views, without moving the artwork on the desktop.
The window retains its title so existing OBS Window Capture selections remain valid.
This does not trim transparent pixels inside an artwork file. Hand movement or
scaling outside the fitted rectangle will be clipped until the window is fitted
again. Use enough padding for the whole animation. Reset capture window restores
automatic window sizing. This changes capture dimensions, so check framing in OBS.
The setting is saved per puppet. For guests, select the guest in Manage Guests and
use Fit guest capture window; the host's capture settings are saved for that slot.



OWNER-ISSUED ACTIVATION CODES (1.10.0)
New installations: accept the agreement, choose Enter activation code, paste the
private PD- code supplied by the publisher, and click Activate. Internet and the
licensing service are required for first activation. Existing registrations keep their number and label. Copies that never used a code
now require one; pending registration alone does not permit use. Known revoked
licences remain revoked unless explicitly restored or reactivated by the owner.
Each installation requires an activation; the code limit is set by the publisher.
Keep your code private. Reinstalling or losing local licence data may require the
publisher to reset its used activations. No automatic free registration remains.

Checks happen at startup (including opening after updates), manually, and through
the live connection described below. An offline app cannot receive a newly
issued revocation until it reconnects. Previously received revocations stay saved. Installing updates alone
does not run a check. No offline countdown or automatic update-enforced check is
claimed. No artwork or personal settings are deleted by licensing.


LIVE LICENCE STATUS AND CONNECTION HISTORY
While Puppet Desk runs, it keeps one authenticated connection for signed status
notifications. Revocation disables puppet control and displays Licence revoked
with Exit Puppet Desk; closing the notice also exits. A disconnected app retains
its last signed status and retries the live connection after about one minute.
New revocations cannot reach offline clients. Heartbeats are not separate HTTP
check requests. Both server and client must be updated for live notifications.
ACTIVATION CONTACT AND PENDING REQUESTS (1.10.1 / build 91)
After accepting the updated agreement, unactivated copies show the activation
prompt before any puppet display or controls are created. Existing installations
that never activated with a code must now activate as well. Previously code-based
activations remain usable unless revoked/reset. A cached legacy active receipt
cannot unlock this update offline.
Contact @DemonSir696 at https://x.com/DemonSir696 for an activation code. Send the
request number displayed on the prompt privately so the owner can match it.
Enter the complete code and click Activate. Cancel/closing the activation dialog
returns to the blocked startup window; Exit closes the app. Artwork is preserved.
Once activated, the existing offline policy remains unchanged.
PUBLIC UPDATE INSTALLATION (1.11.0 / build 105)
Close Puppet Desk, then run Puppet Desk or Update Puppet Desk to install the
latest public release. New users download Install-Puppet-Desk.exe from:
https://github.com/anonimations696/Puppet-Desk/releases/latest
No GitHub login is required for the public download. Both Puppet Desk.exe and
Update Puppet Desk.exe are installed. Saved settings are retained.

PUBLIC STARTUP UPDATE CHECK (1.10.1 / build 91)
After installing this update once, open Puppet Desk normally. The public app
checks the official release, installs an available verified update, and opens
Puppet Desk. The old Update Puppet Desk shortcut still works if present. New
installs create the Puppet Desk shortcut; the updater remains an internal helper.
If the update service is unavailable, a verified installed copy can open under
its normal licence checks. This does not bypass the agreement, activation or a
known revoked licence. When another copy is already running, the update check
still runs but replacement waits until all copies are closed. Startup is not a
background update or an update to an already running performance. Development
keeps its existing private updater flow. Existing older public copies need to
run Update Puppet Desk once to receive this startup-check feature.


## BUILD 92 — HAND HOTKEY BOARD

Open Hands — Live Hand Puppeteering, then Hand Hotkey Board. This separate,
resizable window stays open while the controls, studio or live hands window is
used. Closing the board hides it; saved shortcuts remain available.

Each hand card has a thumbnail and clickable actions. Current left/right hand
cards toggle that hand on/off. Each saved preset has left-hand and right-hand
cards with Load hand and Play animation actions. Load restores the saved first
pose (including size, rotation and placement). Play loads that preset and starts
its saved animation from the beginning, using its saved Loop setting.

Click the shortcut field and press the desired key or key combination. Turn Num
Lock on to assign NumPad0–NumPad9; these are different from the top-row numbers.
Backspace/Delete clears a binding. Escape leaves the field. Holding a shortcut
key does not repeatedly restart its animation. Conflicting facing, editing, or
same-view hand shortcuts are rejected; Windows conflicts show “(in use)”.

Assignments are saved locally for the selected character, puppet slot and view
library. Front, shared Left/Right (Side), and Back have separate assignments.
The same key may be reused in different contexts. Left and Right share the Side
library and retain the existing mirrored poses/animation behaviour. A shortcut
never switches to another character or view. Deleted presets cannot be triggered.

Global applies to the entire hand board, separately from the facing hotkeys.
Checked: hand shortcuts also work while another application is active.
Unchecked: they work only while Puppet Desk controls, the studio, live hands or
this board is active. Shortcuts pause while typing into fields in Puppet Desk.
Key assignments are not included in artwork sent to a multiplayer host.
Available in both editions from build 105.

BUILD 93 — HAND BOARD DRAG SELECTION FIX
Hand Hotkey Board load/play actions preserve the selected editing layer.
Playing a saved hand no longer switches desktop dragging from the puppet to
that hand, including when the hand has a locked joint. Select puppet at the top
of the board selects the puppet for dragging; attached hands follow normally.
The main Hands row now has two equal buttons: Live Hand Puppeteering and
Hand Hotkey Board, for direct access to either window.

BUILD 94 — ASSIGNED HAND BOARD SLOTS
Saved-library entries no longer fill every board card automatically.
Each character, pose and view bank has left/right slots. Unassigned slots are
blank. Load opens the file picker for that slot; choosing the original artwork
also restores its saved animation for this character/view. Use hand applies
the assigned pose; Play animation runs it. Clear empties only that board slot,
leaving its saved animation in the studio library. Four rows are shown initially,
with another empty row provided as the board fills. Assignments survive restart.
Front, side and back banks stay separate; left/right facing share the side bank.
The two Current hand cards show only the currently loaded left and right hands.
Existing hotkeys remain saved but preset keys activate only assigned board hands.

BUILD 95 — LOAD NAMED ANIMATIONS
Each Hand Hotkey Board slot has a separate Load animation button. It opens a
list of saved animation names for the active character and view. Select one and
click Load animation (or double-click it) to assign its hand and saved animation,
including the saved pose, sizes, rotation, keyframes and loop setting.
Load continues to browse image/movie files. Cancel leaves the slot unchanged.
Missing artwork is identified and cannot be loaded until the file is restored.

BUILD 96 — CURRENT HAND STATE BUTTONS
The two Current hand buttons at the top of the Hand Hotkey Board show On when
that hand is loaded and visible, or Off when hidden or unloaded. Clicking toggles
visibility. Their labels also follow hotkeys, animation and other hand controls.
An unloaded hand shows Off with its toggle disabled.

BUILD 97 — PHONE INVITATION LINK
Copy phone link now opens Mobile Connect served by the active internet room,
instead of the discontinued GitHub Pages address. No GitHub login is required.
Keep the host and internet room open while guests use the link. Opening a new
internet room creates a new link; copy and send that new link to phone guests.

