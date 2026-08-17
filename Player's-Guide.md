# Player's Guide

This patch has no settings, no menus, and no content of its own. Installed means enabled. It makes Regions and Societies and the Vanilla Factions Expanded family agree about what counts as a caravan on the world map.

## VFE moving bases are caravans

Vanilla Factions Expanded adds bases that travel across the world map — VFE Core's moving bases and their variants, including the Merchant Guild from VFE Medieval 2. Without this patch, Regions and Societies does not know what these objects are. With this patch, every VFE moving base is classified as a caravan. A moving base neither claims territory nor holds ground as it crosses the world map, exactly like any other caravan under Regions and Societies rules.

## Other VFE faction modules need no patching

The other Vanilla Factions Expanded modules — Empire, Classical, Deserters, Tribals, Insectoids 2 — place ordinary settlements on the world map. Those are already governed by Regions and Societies core without any help from this patch. You do not need this patch for those modules alone; it only matters when moving bases are in play.

## Requirements

- [Regions and Societies](https://steamcommunity.com/sharedfiles/filedetails/?id=3784666060) — the core mod whose territory rules this patch feeds.
- [Vanilla Expanded Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2023507013) — the framework the VFE family is built on.

Load order is handled automatically: the patch declares that it loads after both. If Vanilla Expanded Framework is installed but inactive, the patch stays dormant and does nothing.

## Settings

There are none. Governance toggles live in Regions and Societies core; this patch only tells core what VFE's world objects are.

## Troubleshooting

On startup with the patch active, the log contains one line: `[RegionsAndSocieties.VFECP] Registered the Vanilla Factions Expanded adapter (priority 120).` If that line is present, the patch is working. In developer mode, the debug action **R&S VFE-CP: world-object dump** (under the Regions and Societies category) lists every VFE moving base currently on the world map with its resolved classification.
