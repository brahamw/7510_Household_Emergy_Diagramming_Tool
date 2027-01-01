# 7510_Household Emergy Diagramming Tool

A browser tool for drawing a household as an emergy system, in H. T. Odum's Energy Systems
Language. Made for the first classes of ARCH 7510: it is about reading and drawing the diagram, and does no
emergy accounting.

**Open the tool:** https://brahamw.github.io/7510_Household_Emergy_Diagramming_Tool/ (after GitHub Pages is
turned on; see below).

There is nothing to install. Open the web page, or download `index.html` and double-click it; it
works offline.

## Put it online with GitHub Pages

1. In the repository on GitHub, open **Settings → Pages**. On a free account the repository must be public
   (**Settings → General → Danger Zone → Change visibility**).
2. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and **Save**.
3. After a minute or two the address appears at the top of that page.

Each later push to `main` updates the page.

## Using it

- **Start** with a sample house, an empty house, the Ellis House example, or elements picked from the library.
- Work through **Site**, **Shelter** and **Setting**, then **Show all**.
- **Drag** elements in from the tray; drag from the dots around an element to **connect** it.
- **Tidy layout** arranges everything. **Undo** brings the earlier layout back.
- **File** saves a `.json` file that can be opened again, or exports the picture as SVG (for Illustrator and similar).

Work is kept as one draft in the browser it was made in. Students should save a file to hand in or move to another computer.

### Free placement

Normally an element returns to the layer it belongs to. With **Free placement** on:

- an element stays exactly where it is put: across a boundary, in another layer, or touching another element;
- the squares on each boundary reshape it. Site, Shelter and Setting stay nested;
- an element belongs to the layer its centre is in. Select it and change **Belongs to** if it should be read otherwise.

The setting is saved with the file. Tidy layout puts everything back in rows, keeping each element in the layer it belongs to.

## Credits

Adapted, with permission, from the *Emergy Diagramming Tool* (v6, December 2026) by Qinming Hou.
Houses and the Ellis House example follow W. W. Braham, *Architecture and Systems Ecology* (Routledge, 2016).

Changes from v6: renamed; draws whole houses only; adds Free placement and reshaping of boundaries.

## License

MIT. Copyright (c) 2026-2027 Qinming Hou and William W. Braham. See [LICENSE](LICENSE).
