## Microsoft & SVG

All modern browsers display SVG files without issue. However, Microsoft browsers require that the width and height be specified, in order to display an SVG at the correct size. Pwika therefore uses a responsive SVG for all browsers except Edge and IE, which are given pixel dimensions.

Internet Explorer has a bug where changing a placed PDF’s opacity to 0 **causes a mouseout** if the mouse is over it.
