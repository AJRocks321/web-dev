# BARC OCES 2026 · Physics Ranking

Minimal static ranking page for GitHub Pages.

## Publish
Upload `index.html` and `marks.js` to the repository root. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.

## Update marks
Only edit `marks.js`. Add a subject inside `window.BARC_MARKS.subjects`:
```js
{
  "name": "New Subject",
  "max": 75,
  "marks": {
    "1437": 64,
    "1440": 58,
    "1445": 61
  }
}
```
Use the last four digits of the competition number as the ID. Omit an ID or use `null` if the mark is not released. Do not use zero for a missing mark. Replace `marks.js` on GitHub; the ranking updates automatically.

The page includes the 18 OCES candidates only. EMP-PHD and BF4 are excluded. Abhay Awasthi's MP-II Part A is 41. Missing marks are not included in totals until released.
