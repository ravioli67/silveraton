Chrome & Honey
Project overview

Chrome & Honey is a custom Gentoo Linux desktop environment built around Hyprland.

The project is being developed as a portable, Git-managed dotfiles repository before Gentoo is installed.

The intended installation process is:

bash
git clone https://github.com/USERNAME/chrome-honey.git
cd chrome-honey
./install.sh

Design identity
Project name: Chrome & Honey
Primary aesthetic: Liquid chrome
Desktop appearance: Light silver
Signature accent: Honey gold
Signature geometry: Hexagons and honeycomb patterns
Color palette
Name	Hex
Chrome silver	#D8DCE0
Chrome bright	#F4F5F6
Chrome shadow	#AEB5BC
Honey gold	#DDAC40
Deep honey	#B88624
Honey light	#F5D98B
Graphite	#30343A
Design principles
Light silver desktop environment.
Liquid chrome surfaces and reflective metallic gradients.
Honey gold accents using #DDAC40.
Hexagons as the primary geometric design language.
Hexagonal widgets, icons, and interface elements.
Consistent visual identity across applications.
Signature feature: Honeycomb window transitions

Opening and closing windows should feature a full-screen honeycomb wipe.

Intended animation:

A golden hexagon appears.
Hexagons expand into a honeycomb pattern.
The pattern wipes across the screen.
The window appears or disappears beneath the pattern.
The hexagons retract to reveal the desktop.

Animation color: #DDAC40.

This requires a custom compositor-compatible animation layer or overlay.

Offline-first philosophy

Chrome & Honey must work without an internet connection.

No remote font dependencies.
No remote images or icons.
No online CSS imports.
No network-dependent animations.
Wallpapers, fonts, assets, and scripts should be stored locally.
Internet access should only be necessary for initial downloads, installation, and updates.
Typography

Planned fonts:

Inter: Main interface text.
Space Grotesk: Headings.
JetBrains Mono: Terminal and technical information.

Fonts will be bundled locally inside theme/fonts/.

Current status: Font files have not yet been downloaded or added.

The typography stylesheet has been updated to reference local font files.

Planned software
Gentoo Linux
Hyprland
Waybar
Kitty
Rofi
Hyprlock
Hypridle
Hyprpaper or swww
Mako

Software choices remain provisional.

Repository structure
text
chrome-honey/
├── conversation.md
├── README.md
├── .gitignore
├── config/
│   ├── hypr/
│   ├── waybar/
│   ├── kitty/
│   ├── rofi/
│   ├── hyprlock/
│   └── mako/
├── theme/
│   ├── colors.css
│   ├── hexagons.css
│   ├── chrome.css
│   ├── typography.css
│   ├── fonts/
│   ├── assets/
│   │   └── icons/
│   ├── wallpapers/
│   └── animations/
│       └── honeycomb-wipe/
├── packages/
└── scripts/

Development conventions
Every introduced file must be provided with its complete contents.
No comments inside project files.
Keep directory structures simple.
Keep configurations modular.
Use Git for version control.
Prefer symlinks for integrating dotfiles.
Back up existing configurations during installation.
Separate Gentoo-specific dependencies from portable configurations.
Design for offline operation.
Update this document whenever important decisions are made.
Current progress
Establish project identity.
Choose primary color palette.
Establish liquid chrome aesthetic.
Establish honeycomb design language.
Define honeycomb window transition concept.
Create theme/colors.css.
Create theme/hexagons.css.
Create theme/chrome.css.
Create theme/typography.css.
Create theme/assets/hexagon.svg.
Create theme/assets/honeycomb.svg.
Create theme/wallpapers/chrome-honey.svg.
Establish offline-first font strategy.
Download and add local font files.
Create reusable visual effects.
Develop hexagonal icon system.
Design wallpaper refinements.
Finalize window appearance.
Build Hyprland configuration.
Build desktop interface.
Prototype honeycomb window transitions.
Create installation scripts.
Document Gentoo dependencies.
Test on Gentoo Linux.
Development environment

The project is currently being developed on a school Chromebook using a text editor.

No Linux execution environment is assumed to be available during development.

Files are being created and maintained manually.

Next session

Resume with the visual effects system and continue developing the Chrome & Honey theme.

Remember that local fonts have not yet been added.

Chrome & Honey is intended to become a cohesive, reproducible desktop environment with a distinctive liquid-chrome and golden-honeycomb identity.