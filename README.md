# mytube
mytube
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MyTube</title>
<style>
:root{color-scheme:dark;--bg:#0f0f0f;--panel:#181818;--hover:#272727;--text:#f1f1f1;--muted:#aaa;--red:#ff0033}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:14px Arial, sans-serif}
header{height:62px;position:sticky;top:0;background:var(--bg);display:flex;align-items:center;gap:22px;padding:0 22px;z-index:5;border-bottom:1px solid #222}
.logo{font-size:22px;font-weight:800;white-space:nowrap}.logo span{background:var(--red);padding:5px 8px;border-radius:9px;margin-right:5px}
.search{display:flex;max-width:620px;width:100%;margin:auto}.search input{flex:1;min-width:0;background:#121212;border:1px solid #333;border-radius:22px 0 0 22px;padding:12px 18px;color:white;font-size:15px;outline:none}.search button,.add button{background:#303030;color:white;border:0;padding:0 20px;border-radius:0 22px 22px 0;cursor:pointer}
.layout{display:flex}.sidebar{width:220px;padding:18px 12px;position:fixed;top:62px;bottom:0;overflow:auto}.nav{padding:12px 14px;border-radius:10px;margin-bottom:4px;cursor:pointer}.nav:hover,.nav.active{background:var(--hover)}.content{margin-left:220px;padding:22px 26px;width:calc(100% - 220px)}
h1{font-size:22px;margin:4px 0 20px}.chips{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:22px}.chip{border:0;border-radius:8px;background:#272727;color:white;padding:9px 14px;cursor:pointer}.chip.active{background:white;color:#111}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:26px 16px}.video{cursor:pointer}.thumb{height:145px;border-radius:12px;background:linear-gradient(135deg,#333,#171717);display:flex;align-items:center;justify-content:center;color:#bbb;font-size:14px;position:relative;overflow:hidden}.thumb img{width:100%;height:100%;object-fit:cover}.play{position:absolute;background:#000b;border-radius:20px;padding:8px 12px}.video h3{font-size:15px;line-height:1.4;margin:10px 0 5px}.meta{color:var(--muted);font-size:13px}
.add{display:flex;gap:8px;max-width:720px;margin:0 0 25px}.add input{flex:1;min-width:0;background:#181818;border:1px solid #444;border-radius:8px;padding:12px;color:white}.add button{border-radius:8px;background:var(--red);padding:0 18px}
.player{display:none;max-width:900px;margin:0 auto 28px}.player iframe{width:100%;aspect-ratio:16/9;border:0;border-radius:12px}.player h2{font-size:20px}
.note{color:var(--muted);font-size:13px;line-height:1.5;margin-top:10px}
@media(max-width:700px){header{padding:0 12px;gap:10px}.logo{font-size:17px}.logo span{padding:4px 6px}.sidebar{width:66px;padding:12px 5px}.nav{font-size:0;text-align:center;padding:14px 2px}.nav b{font-size:18px}.content{margin-left:66px;width:calc(100% - 66px);padding:18px 12px}.grid{grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:20px 10px}.thumb{height:105px}.search input{padding:10px}.search button{padding:0 12px}}
</style>
</head>
<body>
<header>
  <div class="logo"><span>▶</span> MyTube</div>
  <form class="search" id="searchForm"><input id="search" placeholder="Search videos" aria-label="Search videos"><button>⌕</button></form>
</header>
<div class="layout">
  <aside class="sidebar">
    <div class="nav active" data-filter="all"><b>⌂</b> Home</div>
    <div class="nav" data-filter="saved"><b>▣</b> Your videos</div>
    <div class="nav" data-filter="saved"><b>▤</b> Library</div>
  </aside>
  <main class="content">
    <h1>Welcome to MyTube</h1>
    <form class="add" id="addForm">
      <input id="videoUrl" placeholder="Paste a YouTube video link here">
      <button type="submit">Add video</button>
    </form>
    <p class="note">Add videos using their YouTube links. This is your own personal video page; videos are played by YouTube's official embedded player.</p>
    <section class="player" id="player">
      <iframe id="frame" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen referrerpolicy="strict-origin-when-cross-origin"></iframe>
      <h2 id="playingTitle"></h2>
    </section>
    <div class="chips"><button class="chip active" data-chip="all">All</button><button class="chip" data-chip="saved">My videos</button></div>
    <div class="grid" id="grid"></div>
  </main>
</div>
<script>
const key='mytube-videos-v1';
let videos=JSON.parse(localStorage.getItem(key)||'[]');
const grid=document.getElementById('grid');
const search=document.getElementById('search');
let filter='all';
function idFromUrl(raw){
  try{const u=new URL(raw);if(u.hostname.includes('youtu.be'))return u.pathname.slice(1).split('/')[0];if(u.hostname.includes('youtube.com')){if(u.pathname==='/watch')return u.searchParams.get('v');const m=u.pathname.match(/\/(embed|shorts)\/([^/?]+)/);if(m)return m[2];}}catch(e){}return null;
}
function showVideo(v){document.getElementById('player').style.display='block';document.getElementById('frame').src='https://www.youtube-nocookie.com/embed/'+encodeURIComponent(v.id);document.getElementById('playingTitle').textContent=v.title;window.scrollTo({top:0,behavior:'smooth'});}
function render(){
 grid.innerHTML='';
 const q=search.value.toLowerCase();
 videos.filter(v=>(filter==='all'||filter==='saved')&&v.title.toLowerCase().includes(q)).forEach((v,i)=>{
  const card=document.createElement('article');card.className='video';
  const thumb=document.createElement('div');thumb.className='thumb';
  const img=document.createElement('img');img.src='https://img.youtube.com/vi/'+encodeURIComponent(v.id)+'/hqdefault.jpg';img.alt='Video thumbnail';img.onerror=()=>{thumb.textContent='YouTube video'};
  thumb.appendChild(img);const play=document.createElement('span');play.className='play';play.textContent='▶';thumb.appendChild(play);
  const title=document.createElement('h3');title.textContent=v.title;
  const meta=document.createElement('div');meta.className='meta';meta.textContent='Added to your MyTube';
  card.append(thumb,title,meta);card.addEventListener('click',()=>showVideo(v));grid.appendChild(card);
 });
 if(!grid.children.length){const p=document.createElement('p');p.className='note';p.textContent='No videos yet. Paste a YouTube link above to add your first video!';grid.appendChild(p);}
}
document.getElementById('addForm').addEventListener('submit',e=>{
 e.preventDefault();const raw=document.getElementById('videoUrl').value.trim();const id=idFromUrl(raw);
 if(!id){alert('Please paste a valid YouTube video link.');return;}
 const v={id,title:'YouTube video'};videos.unshift(v);localStorage.setItem(key,JSON.stringify(videos));document.getElementById('videoUrl').value='';render();showVideo(v);
});
document.getElementById('searchForm').addEventListener('submit',e=>{e.preventDefault();render();});
search.addEventListener('input',render);
document.querySelectorAll('[data-chip],[data-filter]').forEach(el=>el.addEventListener('click',()=>{
 filter=el.dataset.chip||el.dataset.filter;
 document.querySelectorAll('.chip').forEach(c=>c.classList.toggle('active',c.dataset.chip===filter));
 document.querySelectorAll('.nav').forEach(n=>n.classList.toggle('active',n.dataset.filter===filter));
 render();
}));
render();
</script>
</body>
</html>
