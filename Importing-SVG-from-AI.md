Advice (WIP)

1. Keep your design with low amount of groups/compound paths.
2. Save as SVG:
  * Format SVG 1.1
  * Advanced: Decimals 3 **Avoid your design be crippled**
  * Advanced: CSS Properties -> Presentation Attributes **For correct Visualization**
  * Advanced: CSS Properties -> Style elements **To detect Overdrawing**
  * Images: Embed
     

**Overdrawing**: in this mode, since styles are not currently parsed on LW4, hollow, translucent shapes are used. You could detect Overdrawing (_that is, a shape duplicated in the same place, a common issue with groups/compound paths in AI_)