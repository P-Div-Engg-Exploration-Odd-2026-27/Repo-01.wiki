#Introduction:
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Activity A - Existing desktop robots (market study)</title>
<style>
:root{--ink:#1b2430;--muted:#5b6675;--line:#d5dbe3;--paper:#ffffff;--bg:#f3f5f8;--accent:#1f5fbf;--accent-soft:#e6eefb;--warn:#8a5a00;--warn-soft:#fff3d6}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Segoe UI",Roboto,Arial,sans-serif}
header{background:var(--ink);color:#fff;padding:32px 24px 28px}
header .wrap{max-width:1080px;margin:0 auto}
h1{font:600 30px/1.2 Cambria,Georgia,serif;margin:0 0 6px}
header p{margin:0;color:#c8d2e0;max-width:70ch}
main{max-width:1080px;margin:0 auto;padding:24px}
h2{font:600 22px/1.25 Cambria,Georgia,serif;margin:36px 0 12px}
.bar{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0 0}
button,.btn{font:inherit;background:var(--accent);color:#fff;border:0;border-radius:6px;padding:9px 14px;cursor:pointer;text-decoration:none;display:inline-block}
button.ghost,.btn.ghost{background:#fff;color:var(--accent);border:1px solid var(--accent)}
button:focus-visible,a:focus-visible,input:focus-visible+span{outline:3px solid #8fb4f0;outline-offset:2px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(480px,1fr));gap:20px}
.card{background:var(--paper);border:1px solid var(--line);border-radius:10px;overflow:hidden;display:flex;flex-direction:column}
.card h3{margin:0;padding:14px 18px;font:600 19px/1.3 Cambria,Georgia,serif;border-bottom:1px solid var(--line)}
.card h3 small{display:block;font:400 13px "Segoe UI",Arial,sans-serif;color:var(--muted)}
.photo{display:block;position:relative;height:220px;background:var(--accent-soft);cursor:pointer;overflow:hidden}
.photo input{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%}
.photo img{width:100%;height:100%;object-fit:contain;display:none;background:#fff}
.photo.has img{display:block}
.photo span{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;color:var(--accent);text-align:center;padding:12px;font-weight:600}
.photo span small{font-weight:400;color:var(--muted)}
.photo.has span{display:none}
.body{padding:14px 18px 18px;display:flex;flex-direction:column;gap:12px}
table{border-collapse:collapse;width:100%}
.specs td{padding:6px 8px;border-bottom:1px solid var(--line);vertical-align:top;font-size:15px}
.specs td:first-child{width:34%;color:var(--muted)}
.links{display:flex;flex-direction:column;gap:4px;font-size:14px}
.links b{font-size:14px}
a{color:var(--accent)}
.tablewrap{overflow-x:auto;background:var(--paper);border:1px solid var(--line);border-radius:10px}
.cmp th,.cmp td{padding:10px 12px;border-bottom:1px solid var(--line);text-align:left;font-size:15px;white-space:nowrap}
.cmp th{background:var(--accent-soft);font-weight:600}
.cmp tr:last-child td{border-bottom:0}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:20px}
.panel{background:var(--paper);border:1px solid var(--line);border-radius:10px;padding:16px 20px}
.panel.warn{background:var(--warn-soft);border-color:#ecd49a}
.panel h3{margin:0 0 8px;font:600 18px Cambria,Georgia,serif}
.panel ul{margin:0;padding-left:20px}
.panel li{margin:5px 0}
.note{font-size:14px;color:var(--muted)}
#toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--ink);color:#fff;padding:10px 16px;border-radius:6px;display:none}
@media print{header{background:#fff;color:#000;padding:0}header p{color:#333}.bar,.photo input{display:none}body{background:#fff}.card,.panel,.tablewrap{break-inside:avoid}main{padding:0}.photo{height:170px}}
@media(max-width:560px){.grid{grid-template-columns:1fr}}
</style>
</head>
<body>
<header><div class="wrap">
<h1>Activity A: Pertinent information on existing products</h1>
<p>Desktop companion robots compared with our desktop toy (about 15 cm tall, 10 cm wide, 360° head, moving arms, IR presence sensor, rechargeable battery).</p>
<div class="bar">
<button id="copyBtn">Copy comparison table (paste into Google Sheets or Excel)</button>
<button class="ghost" onclick="window.print()">Print or save as PDF</button>
</div>
</div></header>

<main>
<h2>1. Existing products</h2>
<p class="note">Click a photo box to add your own picture of the product from your PC. Use the "Find photos" link to search Google Images. Photos you add stay in this browser.</p>
<div class="grid" id="cards"></div>

<h2>2. Comparison table</h2>
<div class="tablewrap"><table class="cmp" id="cmp"></table></div>
<p class="note">Battery life and weight differ between sources. Values are approximate, so write "approx." in your report.</p>

<h2>3. What this means for our design</h2>
<div class="two">
<div class="panel"><h3>Design takeaways</h3><ul>
<li>Most desktop robots are about 10 to 13 cm tall, so a 15 cm by 10 cm body is a reasonable size.</li>
<li>Typical battery life is 1 to 2 hours, so our one-hour target is realistic.</li>
<li>Products use IR or time-of-flight sensors, touch sensors, and drop sensors, which matches our IR presence sensor.</li>
<li>Servos for head and arms and DC motors for driving are standard.</li>
<li>Add a standby and sleep mode. Eilik goes to standby after 1 minute and sleeps after 15 minutes without interaction.</li>
<li>Use USB-C charging, as these products do.</li>
<li>Market gap: these robots cost about $140 to $500. An Arduino or ESP32 build can be a low-cost alternative.</li>
</ul></div>
<div class="panel warn"><h3>Problems users report</h3><ul>
<li>Eilik: real-world battery life falls short of all-day use, and servo noise is normal.</li>
<li>EMO: needs frequent charging with heavy use.</li>
<li>Loona: a reviewer describes floppy ears and voice command errors.</li>
<li>Vector: voice features now need a subscription or workaround software.</li>
</ul></div>
</div>

<h2>4. Sources</h2>
<div class="panel"><ul id="sources"></ul></div>
</main>
<div id="toast" role="status"></div>

<script>
var products=[
{id:"eilik",name:"Eilik",maker:"Energize Lab",
 specs:[["Size","108 x 105 x 133 mm"],["Weight","230 g"],["Battery","450 mAh Li-Po, about 1.5 hours, USB-C"],["Movement","4 servos (arms, head, body)"],["Sensors","3 touch sensors, vibration sensor"],["Display / sound","OLED screen, 3 W speaker"],["Price","about $139.99"]],
 query:"Eilik robot Energize Lab",
 videos:[["Eilik Robot Review","https://www.youtube.com/watch?v=hW_nYUqYIEo"],["Eilik: Cute or Scary? (unbox and review)","https://www.youtube.com/watch?v=4GoQHnFB8Sc"],["Two Eilik robots live review","https://www.youtube.com/watch?v=O7gUaccfjtU"]]},
{id:"emo",name:"EMO",maker:"Living.AI",
 specs:[["Size","about 9.4 x 6.6 x 11.7 cm (3.7 x 2.6 x 4.6 in)"],["Weight","about 248 g"],["Battery","about 2 to 4 hours (sources differ), dock charging"],["Movement","Wheels with edge detection"],["Sensors","Distance, 4 drop sensors, acceleration, touch, light, wide-angle camera"],["Connectivity","Wi-Fi, Bluetooth 4.2"],["Price","$279, or $379 with charging dock"]],
 query:"EMO AI desktop pet robot Living.AI",
 videos:[["EMO: Go Home unboxing and review","https://www.youtube.com/watch?v=OBaVVAw87S8"],["EMO vs AIBI","https://www.youtube.com/watch?v=e5Y-4xA-MVg"],["EMO 1 year review","https://www.youtube.com/watch?v=sXz2JPeYBCw"]]},
{id:"vector",name:"Vector 2.0",maker:"Anki / Digital Dream Labs",
 specs:[["Size","75 x 100 x 60 mm"],["Weight","185 g"],["Battery","600 mAh, about 1 to 2 hours, returns to dock"],["Movement","Rubber tracks and a lift arm"],["Sensors","HD camera, laser distance sensor, 4 cliff sensors, capacitive touch, 4-microphone array"],["Processor","Qualcomm 200"],["Price","$249.99"]],
 query:"Anki Vector robot Digital Dream Labs",
 videos:[["Fictiv teardown (inside view)","https://www.youtube.com/watch?v=LFB3kCpQ8io"],["Vector robot review (UK)","https://www.youtube.com/watch?v=F-ErirneU7Q"],["Vector honest review","https://www.youtube.com/watch?v=bAZ1YYsFxLI"]]},
{id:"loona",name:"Loona",maker:"KEYi Tech",
 specs:[["Size","about 21 x 17 x 17 cm"],["Weight","about 1.1 kg"],["Battery","1350 mAh, 11.1 V Li-ion, about 2 hours, USB-C"],["Movement","Brushless DC motors and servos"],["Sensors","3D time-of-flight, touch, accelerometer, gyroscope, geomagnetic, 720P camera"],["Display","2.4 inch LCD"],["Price","about $499"]],
 query:"Loona petbot robot KEYi Tech",
 videos:[["Loona: still worth buying in 2026?","https://www.youtube.com/watch?v=ELE_sfFj3zU"],["Loona hands-on review","https://m.youtube.com/watch?v=lzKXhPEVMmQ"],["Loona setup and first impressions","https://www.youtube.com/watch?v=lryASNdblCE"]]}
];
var sources=[
["Energize Lab: what Eilik can do","https://energizelab.com/blogview/550.html"],
["Index Project: Eilik","https://theindexproject.org/award/nominees/8185"],
["Keyi: Eilik buying guide","https://keyirobot.com/blogs/buying-guide/eilik-robot"],
["EMO review (size, sensors, battery)","https://keyirobot.com/en-us/blogs/buying-guide/emo-cute-robot-pet-review-is-livingais-emotional-robot-worth-it"],
["EMO weight and Wi-Fi","https://community.heyupnow.com/d/11054-emo-your-new-ai-buddy"],
["Vector 2.0 specifications","https://theresanaiforthat.com/device/vector-2-0/"],
["Vector sensors","https://robotsguide.com/robots/vector"],
["Loona product information","https://keyirobot.com/en-bh/loona-petbot-app"],
["Loona sensors and battery","https://eu.robotshop.com/products/loona-smart-petbot"]
];
function el(t,c,h){var e=document.createElement(t);if(c)e.className=c;if(h!==undefined)e.innerHTML=h;return e}
var cards=document.getElementById("cards");
products.forEach(function(p){
 var c=el("article","card");
 c.appendChild(el("h3","",p.name+"<small>"+p.maker+"</small>"));
 var ph=el("label","photo");
 ph.innerHTML='<input type="file" accept="image/*" aria-label="Add photo of '+p.name+'"><img alt="Photo of '+p.name+'"><span>Add a photo of '+p.name+'<small>Click to choose a file</small></span>';
 var img=ph.querySelector("img"),inp=ph.querySelector("input");
 try{var saved=localStorage.getItem("photo_"+p.id);if(saved){img.src=saved;ph.classList.add("has")}}catch(e){}
 inp.addEventListener("change",function(){
  var f=inp.files[0];if(!f)return;
  var r=new FileReader();
  r.onload=function(){img.src=r.result;ph.classList.add("has");try{localStorage.setItem("photo_"+p.id,r.result)}catch(e){toast("Photo shown, but too large to remember after closing the page")}};
  r.readAsDataURL(f);
 });
 c.appendChild(ph);
 var b=el("div","body");
 var t=el("table","specs");
 p.specs.forEach(function(s){t.insertAdjacentHTML("beforeend","<tr><td>"+s[0]+"</td><td>"+s[1]+"</td></tr>")});
 b.appendChild(t);
 var l=el("div","links");
 l.innerHTML='<b>Photos</b><a href="https://www.google.com/search?tbm=isch&q='+encodeURIComponent(p.query)+'" target="_blank" rel="noopener">Find photos of '+p.name+'</a><b>Videos</b>'+p.videos.map(function(v){return '<a href="'+v[1]+'" target="_blank" rel="noopener">'+v[0]+'</a>'}).join("");
 b.appendChild(l);
 c.appendChild(b);cards.appendChild(c);
});
var rows=[["Product","Size","Weight","Battery","Key sensors","Movement","Price"],
["Eilik","108 x 105 x 133 mm","230 g","450 mAh, about 1.5 h","Touch (3), vibration","4 servos","about $140"],
["EMO","about 9.4 x 6.6 x 11.7 cm","about 248 g","about 2 to 4 h","Distance, drop, touch, light, camera","Wheels","$279"],
["Vector 2.0","75 x 100 x 60 mm","185 g","600 mAh, about 1 to 2 h","Laser, cliff, touch, mics, camera","Tracks and lift arm","$249.99"],
["Loona","about 21 x 17 x 17 cm","about 1.1 kg","1350 mAh, about 2 h","ToF, touch, IMU, camera","Wheels and servos","about $499"]];
var cmp=document.getElementById("cmp");
rows.forEach(function(r,i){var tr=el("tr");r.forEach(function(x){tr.appendChild(el(i?"td":"th","",x))});cmp.appendChild(tr)});
var src=document.getElementById("sources");
sources.forEach(function(s){src.insertAdjacentHTML("beforeend",'<li><a href="'+s[1]+'" target="_blank" rel="noopener">'+s[0]+'</a></li>')});
function toast(m){var t=document.getElementById("toast");t.textContent=m;t.style.display="block";setTimeout(function(){t.style.display="none"},2600)}
document.getElementById("copyBtn").addEventListener("click",function(){
 var tsv=rows.map(function(r){return r.join("\t")}).join("\n");
 if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(tsv).then(function(){toast("Table copied. Paste it into your sheet.")},function(){fallback(tsv)})}else{fallback(tsv)}
});
function fallback(txt){var a=document.createElement("textarea");a.value=txt;document.body.appendChild(a);a.select();try{document.execCommand("copy");toast("Table copied. Paste it into your sheet.")}catch(e){toast("Copy failed. Select the table and copy it manually.")}document.body.removeChild(a)}
</script>
</body>
</html>