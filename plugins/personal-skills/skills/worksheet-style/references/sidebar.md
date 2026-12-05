# Sidebar for long pages

Taken from a 13-section worksheet page where the pill row at the top stopped being enough: once a reader was in section 9 there was no way to see where they were or jump back without scrolling to the top.

What it does:

- At 1100px and wider, a fixed 236px column on the left with its own scroll (`overscroll-behavior:contain`, so scrolling it doesn't scroll the page). The body gets `padding-left` so nothing sits under it.
- First line is the page title as a link to `#top`, over a 2px ink rule.
- Sections are grouped under small Barlow Condensed headings, with an optional muted sub-label (here: the language).
- Each link sits on a 2px `line` left border. The section being read gets a vermilion border, `accent-tint` fill and vermilion text: the one accent in the sidebar.
- A scroll-spy marks the section whose top has passed 30% of the viewport, and scrolls the sidebar itself so the marked link stays visible.
- Below 1100px the sidebar is hidden and the pill row in the header is shown instead. Above it the pills are hidden, so there is only ever one nav.
- `html{scroll-padding-top:24px}` so a jumped-to heading doesn't touch the top edge.

## CSS

```css
html{scroll-padding-top:24px}
.side{display:none}
.side h4{font-family:"Barlow Condensed",sans-serif;font-weight:700;font-size:17px;line-height:1.1;margin:18px 0 4px;padding-left:10px}
.side h4:first-of-type{margin-top:8px}
.side h4 small{display:block;font-family:"Instrument Sans",sans-serif;font-weight:400;font-size:12.5px;color:var(--ink-muted)}
.side a{display:block;text-decoration:none;padding:4px 10px;border-left:2px solid var(--line);font-size:14px;line-height:1.35}
.side a:hover,.side a:focus-visible{background:var(--neutral-tint);outline:none}
.side a.on{border-left-color:var(--accent);background:var(--accent-tint);color:var(--accent);font-weight:600}
.side .top{font-family:"Barlow Condensed",sans-serif;font-weight:700;font-size:21px;border:0;padding:0 10px 10px;border-bottom:2px solid var(--ink);margin-bottom:6px}
.side .top:hover{background:none}
@media(min-width:1100px){
  body{padding-left:236px}
  .side{display:block;position:fixed;top:0;left:0;bottom:0;width:236px;overflow-y:auto;overscroll-behavior:contain;
        border-right:1px solid var(--line);background:var(--surface);padding:22px 14px 28px 16px;z-index:5}
  .nav{display:none}   /* the pill row in the header */
}
```

## HTML

Put it right after `<body>` (before the header). Every `href` must match a section `id`.

```html
<aside class="side" aria-label="Sections">
<a class="top" href="#top">Page title</a>
<h4>Part 1<small>optional sub-label</small></h4>
<a href="#s11">1·1 First section</a>
<a href="#s12">1·2 Second section</a>
<h4>Review</h4>
<a href="#sheet">Cheat sheet</a>
</aside>
```

## Scroll-spy

```html
<script>
{
const links=[...document.querySelectorAll('.side a[href^="#"]')];
const byId=new Map(links.map(a=>[a.getAttribute('href').slice(1),a]));
const secs=[...byId.keys()].map(id=>document.getElementById(id)).filter(Boolean);
const mark=()=>{
  const y=window.innerHeight*0.3;let cur=secs[0];
  for(const s of secs){if(s.getBoundingClientRect().top<=y)cur=s;}
  links.forEach(a=>a.classList.toggle('on',a===byId.get(cur.id)&&!a.classList.contains('top')));
  const on=byId.get(cur.id);
  if(on&&!on.classList.contains('top')){
    const side=on.closest('.side'),r=on.getBoundingClientRect(),sr=side.getBoundingClientRect();
    if(r.top<sr.top+40||r.bottom>sr.bottom-40)side.scrollTop+=r.top-sr.top-sr.height/2;
  }
};
let raf=0;
window.addEventListener('scroll',()=>{if(!raf)raf=requestAnimationFrame(()=>{raf=0;mark();});},{passive:true});
window.addEventListener('resize',mark);
mark();
}
</script>
```
