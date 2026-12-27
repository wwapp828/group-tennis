const FIXED_COVER_SRC = './cover.jpg';

function renderCover() {
  const stage = document.getElementById('cover-stage');
  stage.innerHTML = FIXED_COVER_SRC
    ? `<img src="${FIXED_COVER_SRC}" alt="三五成群學網球封面" style="width:100%;height:auto;max-height:360px;object-fit:contain;display:block;" onerror="this.outerHTML = \`${DEFAULT_COVER_SVG.replace(/`/g, '\\`')}\`;" />`
    : DEFAULT_COVER_SVG;
}
