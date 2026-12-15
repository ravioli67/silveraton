Chrome & Honey — Project Conversation
Project overview

A custom Gentoo Linux desktop environment built around Hyprland, with a Git-managed configuration repository.

The goal is to make the desktop reproducible and easy to install after a fresh Gentoo installation.

The repository should eventually support:

bash
git clone https://github.com/USERNAME/dotfiles.git
cd dotfiles
./install.sh

Design identity

Project name: Chrome & Honey

Core aesthetic: Futuristic liquid chrome and honeycomb geometry.

Color palette
Color	Hex	Purpose
Silver	#D8DCE0	Primary desktop surfaces
Chrome shadow	#AEB5BC	Metallic shading
Bright silver	#F4F5F6	Highlights
Honey gold	#ddac40	Primary accent
Deep gold	#B88624	Secondary accent
Contrast	#30343A	Text and contrast
Design principles
Light silver desktop environment.
Liquid chrome aesthetic.
Honey gold accents using #ddac40.
Hexagons as the primary geometric design language.
Honeycomb patterns throughout widgets, icons, and interface elements.
Consistent visual identity across all applications.
Signature feature: Honeycomb window transitions

Opening and closing windows should feature a full-screen honeycomb wipe animation.

Intended animation
A golden hexagon appears.
Hexagons expand into a honeycomb pattern.
The pattern wipes across the screen.
The window appears or disappears beneath the pattern.
The hexagons retract to reveal the desktop.

Animation color: #ddac40

This will require investigating a custom compositor-compatible overlay or animation layer. Hyprland's standard window animations alone cannot implement this exact effect.

Planned software
Hyprland — Wayland compositor
Waybar — Status bar
Kitty — Terminal (proposed)
Rofi — Application launcher (proposed)
Hyprlock — Lock screen
Hypridle — Idle management
Hyprpaper or swww — Wallpaper management
Mako — Notifications

These software choices are provisional.

Repository philosophy
Keep configuration modular.
Use Git for version control.
Use symlinks to integrate configurations.
Make installation automated and repeatable.
Back up existing configurations before replacing them.
Separate Gentoo-specific package instructions from desktop configurations.
Avoid unnecessary distribution-specific dependencies.
Document installation and maintenance procedures.
Proposed repository structure
text
dotfiles/
├── conversation.md
├── README.md
├── install.sh
├── packages/
│   └── gentoo.md
├── config/
│   ├── hypr/
│   ├── waybar/
│   ├── kitty/
│   ├── rofi/
│   ├── hyprlock/
│   └── mako/
├── theme/
│   └── chrome-honey/
│       ├── colors.conf
│       ├── assets/
│       │   ├── hexagon.svg
│       │   ├── honeycomb.svg
│       │   └── icons/
│       ├── wallpapers/
│       └── animations/
│           └── honeycomb-wipe/
└── scripts/

Current status
Establish project concept.
Choose project name.
Establish primary color palette.
Establish liquid chrome aesthetic.
Establish honeycomb design language.
Define signature window transition concept.
Finalize window appearance.
Finalize application choices.
Design wallpaper.
Design hexagonal icon system.
Prototype honeycomb window transitions.
Create Hyprland configuration.
Create installation scripts.
Document Gentoo dependencies.
Test on a fresh Gentoo installation.

This document is the evolving design record for Chrome & Honey. Update it as architectural decisions, preferences, and implementation details are established.