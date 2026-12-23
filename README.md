# il-nostro-natale
<!doctype html>
<html lang="it">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Il nostro Natale</title>
<meta name="claude:search" content="Una pagina di auguri di Natale romantica. Si toccano le palline di un albero per scoprire messaggi d’amore. Sfondo blu notte con decorazioni dorate e rosse.">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,600;1,9..144,300&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--notte:#14213d;--abete:#1f5c4a;--oro:#f2c14e;--rosso:#c8374a;--neve:#f4f7fb;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
body{margin:0;min-height:100vh;background:var(--notte);color:var(--neve);font-family:Fraunces,Georgia,serif;font-weight:300;text-align:center}
main{max-width:26rem;margin:auto;padding:2rem 1.25rem}
h1{font-weight:600;font-size:2.4rem;line-height:1.1;margin:0 0 .5rem}
#albero{position:relative;height:22rem;margin:1.5rem 0}
#chioma{position:absolute;inset:0 0 2rem;background:var(--abete);clip-path:polygon(50% 0,72% 30%,63% 30%,86% 62%,74% 62%,100% 100%,0 100%,26% 62%,14% 62%,37% 30%,28% 30%)}
#tronco{position:absolute;bottom:0;left:44%;width:12%;height:2rem;background:#6b4330}
button{position:absolute;width:2.8rem;height:2.8rem;margin-left:-1.4rem;border:0;border-radius:50%;background:var(--rosso);cursor:pointer;font-size:1.3rem;color:var(--notte)}
button.aperta{background:var(--oro)}
button.stella{width:4rem;height:4rem;margin:-1.6rem 0 0 -2rem;border-radius:0;background:var(--oro);clip-path:polygon(50% 0,62% 35%,98% 35%,69% 57%,79% 91%,50% 70%,21% 91%,31% 57%,2% 35%,38% 35%)}
button.stella.aperta{background:var(--neve)}
button:focus-visible{outline:3px solid var(--neve)}
#msg{min-height:6rem;font-size:1.3rem;line-height:1.5;font-style:italic}
</style>
</head>
<body>
<main>
<h1>Buon Natale, amore mio</h1>
<p>Questo posto è solo per te. Tocca le palline, una alla volta, e per ultima la stella.</p>
<div id="albero"><div id="chioma"></div><div id="tronco"></div></div>
<p id="msg" aria-live="polite">Il primo regalo è in basso.</p>
</main>
<script>
const note=[
[30,77,"Con te anche un giorno qualsiasi sembra festa."],
[68,70,"Il tuo sorriso è la mia luce preferita."],
[34,56,"Grazie per la pazienza, anche quando non me la merito."],
[60,44,"Vale un buono: cena al sushi."],
[40,29,"Vale un altro buono: colazione a letto."],
[50,0,"Il nostro primo bacio, da Susumaniello: il regalo è iniziato lì. Ti amo, amore mio."]];
const aperte=new Set();
note.forEach(([x,y,t],i)=>{
const b=document.createElement('button');
b.style.left=x+'%';b.style.top=y+'%';b.textContent='♥';
b.setAttribute('aria-label',i===note.length-1?'Stella':'Pallina '+(i+1));
if(i===note.length-1)b.className='stella';
b.onclick=()=>{b.classList.add('aperta');aperte.add(i);
document.getElementById('msg').textContent=t+(aperte.size===note.length?' Buon Natale ❤️':'')};
document.getElementById('albero').appendChild(b);
});
</script>
</body>
</html>
