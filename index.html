# trading-sim<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>THE TRADER PROJECT</title>
<style>
/* ============================================================
   THE TRADER PROJECT — feuille de style unique
   Palette : "Nuit de Tokyo" — bleu abyssal, cyan signal,
   magenta risque, ambre profit. Rien de générique.
   ============================================================ */

:root{
  /* --- Couleurs --- */
  --abyss:      #05070E;   /* fond le plus profond */
  --deep:       #0A0F1C;   /* fond des panneaux */
  --slate:      #131B2E;   /* surfaces surélevées */
  --line:       rgba(120,160,255,.10);
  --line-hot:   rgba(120,220,255,.28);
  --ink:        #E8EFFF;   /* texte principal */
  --ink-dim:    #7286A8;   /* texte secondaire */
  --cyan:       #22E0FF;   /* signal / interface */
  --amber:      #FFB03A;   /* profit / attention */
  --green:      #21E39B;   /* hausse */
  --red:        #FF3B6B;   /* baisse / risque */
  --violet:     #A97BFF;   /* psychologie */

  /* --- Typo --- */
  --display: 'Georgia', 'Times New Roman', serif;
  --ui: -apple-system, BlinkMacSystemFont, 'Segoe UI', Inter, sans-serif;
  --mono: 'SF Mono', 'JetBrains Mono', 'Consolas', monospace;

  --r: 14px;              /* rayon standard */
  --glass: blur(24px) saturate(160%);
}

*{margin:0;padding:0;box-sizing:border-box}
html,body{height:100%}
body{
  background:var(--abyss);
  color:var(--ink);
  font-family:var(--ui);
  overflow:hidden;
  -webkit-font-smoothing:antialiased;
}

/* Halo lumineux ambiant : donne la profondeur "Iron Man" */
body::before{
  content:'';position:fixed;inset:0;pointer-events:none;z-index:0;
  background:
    radial-gradient(900px 600px at 15% -10%, rgba(34,224,255,.10), transparent 60%),
    radial-gradient(700px 500px at 90% 110%, rgba(169,123,255,.09), transparent 60%);
}
/* Grille technique de fond */
body::after{
  content:'';position:fixed;inset:0;pointer-events:none;z-index:0;opacity:.35;
  background-image:
    linear-gradient(var(--line) 1px, transparent 1px),
    linear-gradient(90deg, var(--line) 1px, transparent 1px);
  background-size:64px 64px;
  mask-image:radial-gradient(ellipse at 50% 40%, #000 20%, transparent 78%);
}

/* ============ NAVIGATION LATÉRALE ============ */
#app{position:relative;z-index:1;display:flex;height:100vh}

nav{
  width:72px;flex-shrink:0;
  background:rgba(10,15,28,.72);
  backdrop-filter:var(--glass);
  border-right:1px solid var(--line);
  display:flex;flex-direction:column;align-items:center;
  padding:18px 0;gap:6px;
}
.logo{
  width:34px;height:34px;border-radius:10px;margin-bottom:20px;
  background:linear-gradient(135deg,var(--cyan),var(--violet));
  display:grid;place-items:center;font-weight:800;font-size:15px;color:#04070F;
  box-shadow:0 0 24px rgba(34,224,255,.45);
  animation:pulse 4s ease-in-out infinite;
}
@keyframes pulse{50%{box-shadow:0 0 38px rgba(34,224,255,.7)}}

.tab{
  width:48px;height:48px;border-radius:12px;border:1px solid transparent;
  background:transparent;color:var(--ink-dim);cursor:pointer;
  display:grid;place-items:center;position:relative;
  transition:all .25s cubic-bezier(.2,.8,.2,1);
}
.tab svg{width:20px;height:20px;stroke:currentColor;fill:none;stroke-width:1.7;
  stroke-linecap:round;stroke-linejoin:round}
.tab:hover{color:var(--ink);background:rgba(255,255,255,.04);transform:translateY(-1px)}
.tab.on{color:var(--cyan);background:rgba(34,224,255,.10);border-color:var(--line-hot)}
.tab.on::before{
  content:'';position:absolute;left:-18px;top:50%;transform:translateY(-50%);
  width:3px;height:22px;border-radius:2px;background:var(--cyan);
  box-shadow:0 0 12px var(--cyan);
}
/* Info-bulle du menu */
.tab::after{
  content:attr(data-t);position:absolute;left:60px;white-space:nowrap;
  background:var(--slate);border:1px solid var(--line-hot);color:var(--ink);
  padding:6px 11px;border-radius:8px;font-size:12px;font-weight:600;
  opacity:0;pointer-events:none;transform:translateX(-6px);transition:.2s;z-index:50;
}
.tab:hover::after{opacity:1;transform:translateX(0)}

.nav-spacer{flex:1}
#sound{width:40px;height:40px;border-radius:10px;border:1px solid var(--line);
  background:transparent;color:var(--ink-dim);cursor:pointer;font-size:15px}
#sound.on{color:var(--cyan);border-color:var(--line-hot)}

/* ============ ZONE ÉCRAN ============ */
main{flex:1;position:relative;overflow:hidden}
.screen{
  position:absolute;inset:0;padding:24px 28px;overflow-y:auto;
  opacity:0;pointer-events:none;transform:scale(.985);
  transition:opacity .4s ease, transform .4s cubic-bezier(.2,.8,.2,1);
}
.screen.on{opacity:1;pointer-events:auto;transform:scale(1)}
.screen::-webkit-scrollbar{width:8px}
.screen::-webkit-scrollbar-thumb{background:var(--line-hot);border-radius:4px}

/* ============ ÉLÉMENTS COMMUNS ============ */
.eyebrow{
  font-family:var(--mono);font-size:10px;letter-spacing:.22em;
  color:var(--cyan);text-transform:uppercase;margin-bottom:6px;
}
h1{font-family:var(--display);font-size:30px;font-weight:400;letter-spacing:-.02em;
  margin-bottom:4px}
h1 em{font-style:italic;color:var(--cyan)}
.sub{color:var(--ink-dim);font-size:13px;margin-bottom:20px}

.card{
  background:linear-gradient(180deg, rgba(19,27,46,.75), rgba(10,15,28,.75));
  backdrop-filter:var(--glass);
  border:1px solid var(--line);border-radius:var(--r);
  padding:16px;position:relative;overflow:hidden;
  transition:border-color .3s, transform .3s;
}
/* Reflet de verre en haut de chaque carte */
.card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:1px;
  background:linear-gradient(90deg,transparent,rgba(255,255,255,.22),transparent);
}
.card:hover{border-color:var(--line-hot)}
.card h3{font-size:11px;font-weight:700;letter-spacing:.1em;color:var(--ink-dim);
  text-transform:uppercase;margin-bottom:12px}

.grid{display:grid;gap:14px}
.num{font-family:var(--mono);font-variant-numeric:tabular-nums}
.up{color:var(--green)} .down{color:var(--red)}

/* Boutons */
button.btn{
  font-family:var(--ui);font-size:13px;font-weight:600;cursor:pointer;
  border-radius:10px;padding:11px 18px;border:1px solid var(--line-hot);
  background:rgba(34,224,255,.08);color:var(--cyan);
  transition:all .18s cubic-bezier(.2,.8,.2,1);position:relative;overflow:hidden;
}
button.btn:hover{background:rgba(34,224,255,.18);transform:translateY(-2px);
  box-shadow:0 8px 22px rgba(34,224,255,.20)}
button.btn:active{transform:translateY(0) scale(.97)}
button.btn:disabled{opacity:.3;cursor:not-allowed;transform:none;box-shadow:none}
button.btn.g{border-color:rgba(33,227,155,.4);background:rgba(33,227,155,.09);color:var(--green)}
button.btn.g:hover{background:rgba(33,227,155,.2);box-shadow:0 8px 22px rgba(33,227,155,.2)}
button.btn.r{border-color:rgba(255,59,107,.4);background:rgba(255,59,107,.09);color:var(--red)}
button.btn.r:hover{background:rgba(255,59,107,.2);box-shadow:0 8px 22px rgba(255,59,107,.2)}
button.btn.ghost{border-color:var(--line);background:transparent;color:var(--ink-dim)}
button.btn.ghost:hover{color:var(--ink);background:rgba(255,255,255,.05);box-shadow:none}

/* Curseurs (sliders) */
.slider-row{margin-bottom:14px}
.slider-row label{display:flex;justify-content:space-between;font-size:12px;
  margin-bottom:7px;color:var(--ink-dim);font-weight:600}
.slider-row label b{font-family:var(--mono);color:var(--ink);font-weight:500}
input[type=range]{
  -webkit-appearance:none;width:100%;height:4px;border-radius:2px;
  background:rgba(255,255,255,.09);outline:none;cursor:pointer;
}
input[type=range]::-webkit-slider-thumb{
  -webkit-appearance:none;width:16px;height:16px;border-radius:50%;
  background:var(--cyan);cursor:pointer;border:3px solid var(--abyss);
  box-shadow:0 0 0 1px var(--cyan), 0 0 14px rgba(34,224,255,.7);
  transition:transform .15s;
}
input[type=range]::-webkit-slider-thumb:hover{transform:scale(1.25)}
input[type=range]::-moz-range-thumb{width:14px;height:14px;border-radius:50%;
  background:var(--cyan);border:3px solid var(--abyss);cursor:pointer}

canvas{display:block;width:100%}

/* ============ 1. SALLE DES MARCHÉS ============ */
#s0 .top{display:grid;grid-template-columns:1fr 460px;gap:14px;margin-bottom:14px}

/* Horloges des places : ouvert / fermé en direct */
#clocks{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;
  background:var(--line);border-top:1px solid var(--line)}
.clk{background:var(--deep);padding:7px 10px;display:flex;
  justify-content:space-between;align-items:center;gap:6px}
.clk .city{font-size:9px;font-weight:700;letter-spacing:.06em;color:var(--ink-dim)}
.clk .t{font-family:var(--mono);font-size:13px;font-weight:600;
  font-variant-numeric:tabular-nums;line-height:1.15}
.clk .st{font-size:8px;font-family:var(--mono);font-weight:700;letter-spacing:.04em}
.clk.open .t{color:var(--green)}
.clk.open .st{color:var(--green)}
.clk.shut .t{color:var(--ink-dim)}
.clk.shut .st{color:var(--ink-dim);opacity:.6}
.clk .dot-i{width:5px;height:5px;border-radius:50%;flex-shrink:0}
.clk.open .dot-i{background:var(--green);box-shadow:0 0 7px var(--green);
  animation:blink 2s infinite}
.clk.shut .dot-i{background:var(--ink-dim);opacity:.4}
.ticker-strip{
  display:flex;gap:0;overflow:hidden;border:1px solid var(--line);
  border-radius:var(--r);background:rgba(10,15,28,.7);backdrop-filter:var(--glass);
  height:52px;align-items:center;margin-bottom:14px;position:relative;
}
.ticker-strip::after{content:'';position:absolute;inset:0;pointer-events:none;
  background:linear-gradient(90deg,var(--abyss),transparent 8%,transparent 92%,var(--abyss))}
.ticker-track{display:flex;gap:34px;padding-left:20px;animation:slide 160s linear infinite;
  white-space:nowrap}
@keyframes slide{to{transform:translateX(-50%)}}
.tk{font-family:var(--mono);font-size:12px;display:flex;gap:8px;align-items:center}
.tk b{color:var(--ink);font-weight:600}

.asset-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(178px,1fr));gap:12px}
.asset{
  background:linear-gradient(180deg, rgba(19,27,46,.7), rgba(10,15,28,.7));
  border:1px solid var(--line);border-radius:12px;padding:13px;cursor:pointer;
  position:relative;overflow:hidden;transition:all .25s cubic-bezier(.2,.8,.2,1);
}
.asset:hover{transform:translateY(-4px);border-color:var(--line-hot);
  box-shadow:0 14px 34px rgba(0,0,0,.6)}
.asset.sel{border-color:var(--cyan);box-shadow:0 0 0 1px var(--cyan),0 0 30px rgba(34,224,255,.16)}
.asset .sym{font-weight:700;font-size:13px;letter-spacing:.02em}
.asset .nm{font-size:10px;color:var(--ink-dim);margin-bottom:9px}
.asset .px{font-family:var(--mono);font-size:19px;font-weight:600;
  font-variant-numeric:tabular-nums;transition:color .3s}
.asset .ch{font-family:var(--mono);font-size:11px;font-weight:600}
.asset canvas{margin-top:8px;height:32px;opacity:.85}
/* Flash lors d'un changement de prix */
.asset.flash-up{animation:fu .6s}
.asset.flash-dn{animation:fd .6s}
@keyframes fu{0%{background:rgba(33,227,155,.20)}100%{}}
@keyframes fd{0%{background:rgba(255,59,107,.20)}100%{}}

/* Carte du monde */
#worldwrap{position:relative;height:100%;min-height:230px}
.mkt-dot{position:absolute;width:8px;height:8px;border-radius:50%;
  transform:translate(-50%,-50%);cursor:pointer}
.mkt-dot::after{content:'';position:absolute;inset:-5px;border-radius:50%;
  border:1px solid currentColor;animation:ring 2.4s ease-out infinite;opacity:0}
@keyframes ring{0%{transform:scale(.5);opacity:.9}100%{transform:scale(2.6);opacity:0}}
.mkt-dot .lbl{position:absolute;left:13px;top:-6px;font-family:var(--mono);
  font-size:9px;white-space:nowrap;color:var(--ink-dim)}

/* ============ 2. POURQUOI ============ */
#s1 .wrap{display:grid;grid-template-columns:290px 1fr;gap:16px;height:calc(100% - 78px)}
.force-bar{height:3px;border-radius:2px;background:rgba(255,255,255,.07);
  margin-top:6px;overflow:hidden}
.force-bar i{display:block;height:100%;width:50%;border-radius:2px;
  transition:width .3s cubic-bezier(.2,.8,.2,1), background .3s}

/* ============ 3. PIÈGES ============ */
.strat{
  border:1px solid var(--line);border-radius:12px;padding:16px;cursor:pointer;
  background:rgba(19,27,46,.5);transition:all .25s;text-align:left;
}
.strat:hover{border-color:var(--line-hot);transform:translateY(-3px);
  background:rgba(19,27,46,.9)}
.strat.sel{border-color:var(--cyan);background:rgba(34,224,255,.06)}
.strat .t{font-weight:700;font-size:14px;margin-bottom:4px}
.strat .d{font-size:11px;color:var(--ink-dim);line-height:1.5}
.strat .q{font-family:var(--display);font-style:italic;font-size:12px;
  color:var(--amber);margin-top:8px}

/* KPI */
.kpi{text-align:left}
.kpi .k{font-size:10px;letter-spacing:.1em;color:var(--ink-dim);text-transform:uppercase;
  font-weight:700}
.kpi .v{font-family:var(--mono);font-size:24px;font-weight:600;margin-top:3px;
  font-variant-numeric:tabular-nums}
.kpi .h{font-size:10px;color:var(--ink-dim);margin-top:2px}

/* ============ 4. TRADING ============ */
#s3 .layout{display:grid;grid-template-columns:1fr 268px;gap:14px;height:calc(100% - 78px)}
.pos-badge{display:inline-flex;align-items:center;gap:6px;padding:5px 11px;
  border-radius:20px;font-size:11px;font-weight:700;font-family:var(--mono)}
.pos-badge.flat{background:rgba(114,134,168,.14);color:var(--ink-dim)}
.pos-badge.long{background:rgba(33,227,155,.14);color:var(--green)}
.pos-badge.short{background:rgba(255,59,107,.14);color:var(--red)}
.blip{width:6px;height:6px;border-radius:50%;background:currentColor;
  animation:blink 1.4s infinite}
@keyframes blink{50%{opacity:.25}}

/* ============ 5. PLAN ============ */
.plan-out{font-family:var(--mono);font-size:12px;line-height:1.9}
.plan-out .row{display:flex;justify-content:space-between;padding:7px 0;
  border-bottom:1px solid var(--line)}
.verdict{padding:12px 14px;border-radius:10px;font-size:12px;font-weight:600;
  margin-top:12px;line-height:1.5}

/* Encart patrimoine : le chiffre qu'on regarde en premier, mis en avant. */
.wealth{
  border:1px solid var(--line-hot);border-radius:12px;padding:12px;
  background:linear-gradient(160deg, rgba(34,224,255,.07), rgba(10,15,28,.85));
  position:relative;overflow:hidden;flex-shrink:0;
}
.wealth::before{
  content:'';position:absolute;top:0;left:0;right:0;height:1px;
  background:linear-gradient(90deg,transparent,rgba(120,220,255,.5),transparent);
}
.wealth .big{font-family:var(--mono);font-size:26px;font-weight:700;
  font-variant-numeric:tabular-nums;line-height:1.1;letter-spacing:-.02em}
.wealth .gain{font-family:var(--mono);font-size:14px;font-weight:700;
  font-variant-numeric:tabular-nums;margin-top:2px}
.wealth-row{display:flex;justify-content:space-between;font-family:var(--mono);
  font-size:10.5px;padding:3px 0;font-variant-numeric:tabular-nums}
.wealth-row span:first-child{color:var(--ink-dim)}
.wealth-sep{height:1px;background:var(--line);margin:8px 0}
/* Barre : part du patrimoine réellement engagée sur le marché */
.deploy{height:4px;border-radius:2px;background:rgba(255,255,255,.07);
  overflow:hidden;margin-top:5px}
.deploy i{display:block;height:100%;background:var(--amber);transition:width .3s}

/* ============ 7. TERMINAL ============ */
/* Le terminal remplit l'écran : panneaux fixes, seul le contenu interne défile. */
#s6{padding:0;display:flex;flex-direction:column;overflow:hidden}
.term-top{display:flex;align-items:center;gap:14px;padding:9px 14px;
  border-bottom:1px solid var(--line);background:rgba(10,15,28,.85);flex-shrink:0}
.term-sym{font-weight:800;font-size:15px;letter-spacing:.02em}
.term-px{font-family:var(--mono);font-size:20px;font-weight:600;
  font-variant-numeric:tabular-nums;transition:color .2s}
.term-stat{font-family:var(--mono);font-size:10px;color:var(--ink-dim);line-height:1.35}
.term-stat b{display:block;color:var(--ink);font-size:11px;font-weight:600}

/* Sélecteurs d'unité de temps et de type de graphe */
.seg{display:flex;border:1px solid var(--line);border-radius:8px;overflow:hidden}
.seg button{background:transparent;border:0;color:var(--ink-dim);cursor:pointer;
  font-family:var(--mono);font-size:10px;font-weight:700;padding:5px 9px;
  transition:all .15s;border-right:1px solid var(--line)}
.seg button:last-child{border-right:0}
.seg button:hover{color:var(--ink);background:rgba(255,255,255,.04)}
.seg button.on{background:rgba(34,224,255,.14);color:var(--cyan)}

.term-body{flex:1;display:grid;grid-template-columns:44px 1fr 214px 250px;
  min-height:0;overflow:hidden}

/* Barre d'outils de dessin, façon TradingView */
.tools{border-right:1px solid var(--line);display:flex;flex-direction:column;
  align-items:center;padding:8px 0;gap:4px;background:rgba(10,15,28,.5)}
.tool{width:32px;height:32px;border-radius:8px;border:1px solid transparent;
  background:transparent;color:var(--ink-dim);cursor:pointer;display:grid;
  place-items:center;transition:all .15s;position:relative}
.tool svg{width:16px;height:16px;stroke:currentColor;fill:none;stroke-width:1.6;
  stroke-linecap:round;stroke-linejoin:round}
.tool:hover{color:var(--ink);background:rgba(255,255,255,.05)}
.tool.on{color:var(--cyan);background:rgba(34,224,255,.12);border-color:var(--line-hot)}
.tool::after{content:attr(data-t);position:absolute;left:38px;white-space:nowrap;
  background:var(--slate);border:1px solid var(--line-hot);padding:4px 8px;
  border-radius:6px;font-size:10px;font-weight:600;color:var(--ink);opacity:0;
  pointer-events:none;transition:.15s;z-index:60}
.tool:hover::after{opacity:1}

#termChart{cursor:crosshair;display:block;position:absolute;inset:0;
  width:100%;height:100%}
.chart-cell{position:relative;min-width:0;border-right:1px solid var(--line);overflow:hidden}

/* Carnet d'ordres */
.book{border-right:1px solid var(--line);display:flex;flex-direction:column;
  min-height:0;background:rgba(10,15,28,.4)}
.book-h{font-family:var(--mono);font-size:9px;letter-spacing:.08em;color:var(--ink-dim);
  padding:8px 10px 6px;display:flex;justify-content:space-between;
  border-bottom:1px solid var(--line);font-weight:700;flex-shrink:0}
.book-rows{flex:1;overflow:hidden;display:flex;flex-direction:column;justify-content:center}
.brow{position:relative;display:flex;justify-content:space-between;
  padding:2px 10px;font-family:var(--mono);font-size:10.5px;
  font-variant-numeric:tabular-nums;cursor:pointer;line-height:1.5}
.brow:hover{background:rgba(255,255,255,.05)}
/* La barre de profondeur : la largeur du dos coloré = la quantité disponible */
.brow i{position:absolute;top:0;bottom:0;right:0;opacity:.20;transition:width .25s}
.brow span{position:relative;z-index:1}
.brow.ask i{background:var(--red)} .brow.ask .p{color:var(--red)}
.brow.bid i{background:var(--green)} .brow.bid .p{color:var(--green)}
.brow .q{color:var(--ink-dim)}
.book-spread{padding:5px 10px;text-align:center;font-family:var(--mono);font-size:10px;
  color:var(--amber);border-top:1px solid var(--line);border-bottom:1px solid var(--line);
  background:rgba(255,176,58,.05);flex-shrink:0}

/* Panneau d'ordres */
.pad{padding:12px;overflow-y:auto;display:flex;flex-direction:column;gap:11px}
.pad-lbl{font-size:9px;letter-spacing:.1em;color:var(--ink-dim);font-weight:700;
  text-transform:uppercase;margin-bottom:5px}
.pad input[type=number]{width:100%;background:rgba(5,7,14,.7);border:1px solid var(--line);
  border-radius:7px;color:var(--ink);font-family:var(--mono);font-size:12px;
  padding:7px 9px;outline:none;transition:border-color .15s}
.pad input[type=number]:focus{border-color:var(--cyan)}
.chk{display:flex;align-items:center;gap:7px;font-size:11px;color:var(--ink-dim);
  cursor:pointer;user-select:none}
.chk input{accent-color:var(--cyan);cursor:pointer}

/* Table des positions/ordres */
.tbl{font-family:var(--mono);font-size:10px;width:100%;border-collapse:collapse}
.tbl th{text-align:left;color:var(--ink-dim);font-weight:700;font-size:9px;
  letter-spacing:.06em;padding:4px 3px;border-bottom:1px solid var(--line)}
.tbl td{padding:4px 3px;border-bottom:1px solid rgba(120,160,255,.05)}
.x-btn{background:none;border:0;color:var(--ink-dim);cursor:pointer;font-size:12px;padding:0 3px}
.x-btn:hover{color:var(--red)}

/* ============ 6. DÉFI ============ */
#survivors{display:grid;grid-template-columns:repeat(50,1fr);gap:2px}
.dot{aspect-ratio:1;border-radius:1px;background:rgba(255,255,255,.05);
  transition:background .2s}

/* Toast */
#toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,90px);
  background:var(--slate);border:1px solid var(--line-hot);border-radius:12px;
  padding:12px 20px;font-size:13px;font-weight:600;z-index:200;
  transition:transform .4s cubic-bezier(.2,.8,.2,1);box-shadow:0 14px 44px rgba(0,0,0,.7)}
#toast.on{transform:translate(-50%,0)}

.fade-in{animation:fi .5s ease both}
@keyframes fi{from{opacity:0;transform:translateY(10px)}}

@media (max-width:900px){
  #s1 .wrap,#s3 .layout,#s0 .top{grid-template-columns:1fr!important}
  /* Terminal : on masque le carnet, on garde graphe + ordres */
  .term-body{grid-template-columns:44px 1fr 220px}
  .book{display:none}
  .term-top{flex-wrap:wrap;gap:8px}
}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<!-- Bilan de fin de backtest -->
<div id="btReport" style="position:fixed;inset:0;z-index:100;display:none;
  align-items:center;justify-content:center;background:rgba(4,7,12,.82);backdrop-filter:blur(6px)">
  <div style="background:var(--panel,#0c1118);border:1px solid var(--line,#1c2634);
    border-radius:14px;padding:28px 30px;max-width:520px;width:92%;
    box-shadow:0 30px 80px rgba(0,0,0,.6);font-family:var(--mono,monospace)">
    <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:4px">
      <div style="font-size:11px;letter-spacing:4px;color:var(--ink-dim);text-transform:uppercase">Bilan du backtest</div>
      <div style="font-size:10px;color:var(--ink-dim)">AAPL · 2015 → 2017</div>
    </div>
    <div id="btVerdict" style="font-size:24px;font-weight:700;margin:6px 0 18px"></div>
    <div id="btStats" style="display:grid;grid-template-columns:1fr 1fr;gap:10px 22px"></div>
    <div id="btNote" style="margin-top:18px;font-size:12px;line-height:1.6;color:var(--ink-dim)"></div>
    <button id="btClose" style="margin-top:22px;width:100%;padding:11px 0;cursor:pointer;
      background:var(--cyan,#22e0ff);color:#04121a;border:none;border-radius:8px;
      font-weight:700;font-family:var(--mono,monospace);letter-spacing:1px">Fermer</button>
  </div>
</div>
<div id="app">

  <!-- ============ NAVIGATION ============ -->
  <nav>
    <div class="logo">T</div>
    <button class="tab on" data-i="6" data-t="Terminal — simulateur complet">
      <svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><path d="M8 21h8M12 17v4M6 13l3-4 2.5 3L17 7"/></svg></button>
    <div class="nav-spacer"></div>
    <button id="sound" title="Bruitages">♪</button>
  </nav>

  <main>

  <!-- ================= 0 · SALLE DES MARCHÉS ================= -->
  <section class="screen" id="s0">
    <div class="eyebrow">Direct · Simulation</div>
    <h1>La salle des <em>marchés</em></h1>
    <p class="sub">Un vrai krach à gauche. Le monde qui se réveille et s'endort à droite. Les actifs vivent en bas.</p>

    <div class="ticker-strip"><div class="ticker-track" id="ticker"></div></div>

    <div class="top">
      <div class="card" style="padding:0;display:flex;flex-direction:column">
        <div style="display:flex;justify-content:space-between;align-items:flex-start;
             padding:14px 16px 8px;gap:10px">
          <div>
            <div style="font-size:16px;font-weight:700" id="hTitle">S&P 500</div>
            <div style="font-size:10px;color:var(--ink-dim)" id="hSub">
              données historiques réelles · clôtures mensuelles</div>
          </div>
          <div class="seg" id="hPick">
            <button data-h="crash08" class="on">2008</button>
            <button data-h="covid">2020</button>
            <button data-h="dotcom">2000</button>
            <button data-h="btc17">BTC 2017</button>
          </div>
        </div>
        <canvas id="mainChart" style="height:262px"></canvas>
        <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;
             padding:10px 16px 14px;border-top:1px solid var(--line)">
          <div class="kpi"><div class="k">Sommet</div>
            <div class="v" id="hPeak" style="font-size:15px">—</div></div>
          <div class="kpi"><div class="k">Creux</div>
            <div class="v" id="hLow" style="font-size:15px;color:var(--red)">—</div></div>
          <div class="kpi"><div class="k">Chute</div>
            <div class="v" id="hDD" style="font-size:15px;color:var(--red)">—</div></div>
          <div class="kpi"><div class="k">Retour au sommet</div>
            <div class="v" id="hRec" style="font-size:15px">—</div></div>
        </div>
      </div>

      <div class="card" style="padding:0;display:flex;flex-direction:column">
        <div style="display:flex;justify-content:space-between;align-items:center;
             padding:14px 16px 8px">
          <h3 style="margin:0">Places financières</h3>
          <div class="num" id="utcNow" style="font-size:11px;color:var(--cyan)">UTC —</div>
        </div>
        <div id="worldwrap" style="flex:1;min-height:300px">
          <canvas id="worldMap" style="height:100%"></canvas>
        </div>
        <div id="clocks"></div>
      </div>
    </div>

    <div class="asset-grid" id="assets"></div>
  </section>

  <!-- ================= 1 · POURQUOI UN PRIX MONTE ================= -->
  <section class="screen" id="s1">
    <div class="eyebrow">Laboratoire</div>
    <h1>Pourquoi un prix <em>monte</em> ?</h1>
    <p class="sub">Bouge les curseurs. Le marché répond en direct.</p>

    <div class="wrap">
      <div class="card" id="forces" style="overflow-y:auto"></div>
      <div class="card" style="padding:0;display:flex;flex-direction:column">
        <canvas id="whyChart" style="flex:1"></canvas>
        <div style="padding:14px 16px;border-top:1px solid var(--line);
             display:grid;grid-template-columns:repeat(3,1fr);gap:14px">
          <div class="kpi"><div class="k">Valeur estimée</div>
            <div class="v" id="wFair" style="color:var(--cyan)">100</div>
            <div class="h">ce que vaut l'entreprise</div></div>
          <div class="kpi"><div class="k">Prix du marché</div>
            <div class="v" id="wPx">100</div>
            <div class="h">ce que les gens paient</div></div>
          <div class="kpi"><div class="k">Écart</div>
            <div class="v" id="wGap">0%</div>
            <div class="h" id="wGapH">prix = valeur</div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= 2 · LES PIÈGES ================= -->
  <section class="screen" id="s2">
    <div class="eyebrow">Test grandeur nature</div>
    <h1>Les <em>pièges</em></h1>
    <p class="sub">Choisis une méthode. On la joue 400 fois. On regarde ce qui reste.</p>

    <div class="grid" id="strats" style="grid-template-columns:repeat(4,1fr);margin-bottom:14px"></div>

    <div style="display:flex;gap:10px;align-items:center;margin-bottom:14px">
      <button class="btn" id="runSim">Lancer 400 trades</button>
      <button class="btn ghost" id="runAll">Comparer les 4</button>
      <span id="simStatus" style="font-family:var(--mono);font-size:11px;color:var(--ink-dim)"></span>
    </div>

    <div class="grid" style="grid-template-columns:1fr 300px">
      <div class="card" style="padding:0">
        <canvas id="simChart" style="height:270px"></canvas>
      </div>
      <div class="card">
        <h3>Résultat sur 400 trades</h3>
        <div class="grid" style="grid-template-columns:1fr 1fr;gap:16px" id="simKpi"></div>
        <div id="simVerdict" class="verdict" style="display:none"></div>
      </div>
    </div>
  </section>

  <!-- ================= 3 · LE VRAI TRADING ================= -->
  <section class="screen" id="s3">
    <div class="eyebrow">Simulateur</div>
    <h1>Le vrai <em>trading</em></h1>
    <p class="sub">Entrer. Sortir. Attendre. Réduire le risque. À toi.</p>

    <div class="layout">
      <div class="card" style="padding:0;display:flex;flex-direction:column">
        <div style="display:flex;justify-content:space-between;align-items:center;
             padding:13px 16px;border-bottom:1px solid var(--line)">
          <div style="display:flex;gap:12px;align-items:center">
            <span id="tPos" class="pos-badge flat"><i class="blip"></i>NEUTRE</span>
            <span class="num" id="tPx" style="font-size:19px;font-weight:600">100.00</span>
            <span class="num" id="tPnl" style="font-size:12px;font-weight:600"></span>
          </div>
          <div style="display:flex;gap:8px;align-items:center">
            <span style="font-family:var(--mono);font-size:11px;color:var(--ink-dim)"
              id="tCount">0 trades</span>
            <button class="btn ghost" id="tPlay" style="padding:7px 14px">⏸ Pause</button>
            <button class="btn ghost" id="tReset" style="padding:7px 14px">Réinitialiser</button>
          </div>
        </div>
        <canvas id="tradeChart" style="flex:1"></canvas>
        <div style="padding:12px 16px;border-top:1px solid var(--line);display:flex;gap:9px">
          <button class="btn g" id="bLong" style="flex:1">Acheter</button>
          <button class="btn r" id="bShort" style="flex:1">Vendre à découvert</button>
          <button class="btn" id="bClose" style="flex:1" disabled>Clôturer</button>
        </div>
      </div>

      <div style="display:flex;flex-direction:column;gap:14px;overflow-y:auto">
        <div class="card">
          <h3>Risque par trade</h3>
          <div class="slider-row">
            <label>Part du capital engagée <b id="riskV">2%</b></label>
            <input type="range" id="risk" min="0.5" max="25" step="0.5" value="2">
          </div>
          <div style="font-size:11px;color:var(--ink-dim);line-height:1.5" id="riskNote"></div>
        </div>
        <div class="card">
          <h3>Ton compte</h3>
          <div class="grid" style="grid-template-columns:1fr 1fr;gap:15px" id="tKpi"></div>
        </div>
        <div class="card" style="padding:0">
          <h3 style="padding:16px 16px 0">Courbe de capital</h3>
          <canvas id="eqChart" style="height:110px"></canvas>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= 4 · TON PLAN ================= -->
  <section class="screen" id="s4">
    <div class="eyebrow">Configuration</div>
    <h1>Construis ton <em>plan</em></h1>
    <p class="sub">Chaque réglage change ton espérance de survie. Elle se recalcule en direct.</p>

    <div class="grid" style="grid-template-columns:340px 1fr 300px">
      <div class="card" id="planCtl"></div>
      <div class="card" style="padding:0;display:flex;flex-direction:column">
        <h3 style="padding:16px 16px 0">1 000 vies simulées en parallèle</h3>
        <canvas id="planChart" style="height:300px"></canvas>
      </div>
      <div class="card">
        <h3>Diagnostic</h3>
        <div class="plan-out" id="planOut"></div>
        <div class="verdict" id="planVerdict"></div>
      </div>
    </div>
  </section>

  <!-- ================= 5 · DÉFI ULTIME ================= -->
  <section class="screen" id="s5">
    <div class="eyebrow">Épreuve finale</div>
    <h1>Survivre à <em>1 000 trades</em></h1>
    <p class="sub">L'objectif n'est pas de devenir riche. C'est d'être encore là à la fin.</p>

    <div class="grid" style="grid-template-columns:1fr 320px">
      <div style="display:flex;flex-direction:column;gap:14px">
        <div class="card" style="padding:0">
          <canvas id="chChart" style="height:250px"></canvas>
        </div>
        <div class="card">
          <h3>500 traders lancés en même temps · chaque carré est une personne</h3>
          <div id="survivors"></div>
          <div style="display:flex;gap:18px;margin-top:12px;font-size:10px;
               font-family:var(--mono);color:var(--ink-dim)">
            <span><i style="display:inline-block;width:8px;height:8px;background:var(--green);
              border-radius:1px;margin-right:5px"></i>encore en vie</span>
            <span><i style="display:inline-block;width:8px;height:8px;background:var(--red);
              border-radius:1px;margin-right:5px"></i>ruiné</span>
          </div>
        </div>
      </div>

      <div style="display:flex;flex-direction:column;gap:14px">
        <div class="card">
          <h3>Ton réglage</h3>
          <div class="slider-row">
            <label>Risque par trade <b id="chRiskV">2%</b></label>
            <input type="range" id="chRisk" min="0.5" max="25" step="0.5" value="2">
          </div>
          <div class="slider-row">
            <label>Ton avantage <b id="chEdgeV">+2%</b></label>
            <input type="range" id="chEdge" min="-4" max="8" step="0.5" value="2">
          </div>
          <button class="btn" id="chRun" style="width:100%;margin-top:6px">Lancer l'épreuve</button>
        </div>
        <div class="card">
          <h3>Bilan</h3>
          <div class="grid" style="grid-template-columns:1fr 1fr;gap:16px" id="chKpi"></div>
          <div class="verdict" id="chVerdict" style="display:none"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= 6 · TERMINAL COMPLET ================= -->
  <section class="screen on" id="s6">

    <!-- Bandeau supérieur : symbole, prix, OHLC, unité de temps, outils -->
    <div class="term-top">
      <div>
        <select id="xMode" style="background:var(--panel,#0c1118);color:var(--amber,#ffb020);
          border:1px solid var(--line,#1c2634);border-radius:6px;padding:4px 8px;
          font-family:var(--mono);font-weight:700;font-size:12px;cursor:pointer;outline:none;margin-right:8px">
          <option value="live">Mode libre</option>
          <option value="backtest">Backtest réel</option>
        </select>
      </div>
      <div>
        <select id="xAsset" style="background:var(--panel,#0c1118);color:var(--cyan,#22e0ff);
          border:1px solid var(--line,#1c2634);border-radius:6px;padding:4px 8px;
          font-family:var(--mono);font-weight:700;font-size:15px;cursor:pointer;outline:none"></select>
        <div id="xAssetNm" style="font-size:9px;color:var(--ink-dim);font-family:var(--mono);margin-top:2px">simulé</div>
      </div>
      <div class="term-px" id="xPx">100.00</div>
      <div class="term-stat" id="xChg">—</div>
      <div id="xNews" style="flex:1;min-width:120px;font-family:var(--mono);font-size:10px;
        color:var(--amber,#ffb020);opacity:0;transition:opacity .4s;white-space:nowrap;
        overflow:hidden;text-overflow:ellipsis"></div>
      <div style="display:flex;gap:12px" class="term-stat">
        <div>O<b id="xO">—</b></div><div>H<b id="xH">—</b></div>
        <div>B<b id="xL">—</b></div><div>C<b id="xC">—</b></div>
      </div>
      <div class="seg" id="xTf">
        <button data-tf="1" class="on">1m</button><button data-tf="5">5m</button>
        <button data-tf="15">15m</button><button data-tf="60">1h</button>
      </div>
      <div class="seg" id="xType">
        <button data-ty="candle" class="on">Bougies</button>
        <button data-ty="line">Ligne</button>
        <button data-ty="area">Aire</button>
      </div>
      <div class="seg" id="xInd">
        <button data-in="ema" class="on">EMA</button>
        <button data-in="bb">Bollinger</button>
        <button data-in="vol" class="on">Volume</button>
        <button data-in="rsi">RSI</button>
      </div>
      <div style="flex:1"></div>
      <button class="btn ghost" id="xRunAll" style="padding:6px 12px;display:none">Dérouler tout ⏩</button>
      <button class="btn ghost" id="xSpeed" style="padding:6px 12px">Vitesse : Normal</button>
      <button class="btn ghost" id="xPlay" style="padding:6px 12px">⏸</button>
      <button class="btn ghost" id="xReset" style="padding:6px 12px">Réinitialiser</button>
    </div>

    <div class="term-body">

      <!-- Outils de dessin -->
      <div class="tools" id="xTools">
        <button class="tool on" data-tool="cross" data-t="Curseur">
          <svg viewBox="0 0 24 24"><path d="M12 2v20M2 12h20"/></svg></button>
        <button class="tool" data-tool="trend" data-t="Ligne de tendance">
          <svg viewBox="0 0 24 24"><path d="M4 19L20 5"/><circle cx="4" cy="19" r="2"/><circle cx="20" cy="5" r="2"/></svg></button>
        <button class="tool" data-tool="hline" data-t="Ligne horizontale">
          <svg viewBox="0 0 24 24"><path d="M3 12h18"/><circle cx="12" cy="12" r="2"/></svg></button>
        <button class="tool" data-tool="rect" data-t="Rectangle / zone">
          <svg viewBox="0 0 24 24"><rect x="3" y="6" width="18" height="12" rx="1"/></svg></button>
        <button class="tool" data-tool="fib" data-t="Retracement de Fibonacci">
          <svg viewBox="0 0 24 24"><path d="M3 5h18M3 10h18M3 14h18M3 19h18"/></svg></button>
        <button class="tool" data-tool="measure" data-t="Mesurer">
          <svg viewBox="0 0 24 24"><path d="M2 12h20M6 8v8M18 8v8"/></svg></button>
        <div style="flex:1"></div>
        <button class="tool" id="xClear" data-t="Tout effacer">
          <svg viewBox="0 0 24 24"><path d="M3 6h18M8 6V4h8v2M19 6l-1 14H6L5 6"/></svg></button>
      </div>

      <!-- Graphique -->
      <div class="chart-cell"><canvas id="termChart"></canvas></div>

      <!-- Carnet d'ordres -->
      <div class="book">
        <div class="book-h"><span>PRIX</span><span>QUANTITÉ</span></div>
        <div class="book-rows">
          <div id="xAsks"></div>
          <div class="book-spread" id="xSpread">spread —</div>
          <div id="xBids"></div>
        </div>
        <div style="padding:8px 10px;border-top:1px solid var(--line);flex-shrink:0">
          <div class="pad-lbl">Déséquilibre du carnet</div>
          <div style="height:5px;border-radius:3px;background:var(--red);overflow:hidden">
            <div id="xImb" style="height:100%;width:50%;background:var(--green);
              transition:width .3s"></div>
          </div>
          <div style="font-family:var(--mono);font-size:9px;color:var(--ink-dim);margin-top:5px"
            id="xImbT">acheteurs 50% · vendeurs 50%</div>
        </div>
      </div>

      <!-- Panneau d'ordres + positions -->
      <div class="pad">

        <!-- Encart patrimoine : départ, investi, gain € et % -->
        <div class="wealth">
          <div class="pad-lbl" style="margin-bottom:2px">Patrimoine</div>
          <div class="big" id="wNow">10 000 €</div>
          <div class="gain" id="wGain">+0 € · +0,00 %</div>
          <div class="wealth-sep"></div>
          <div class="wealth-row"><span>Départ</span><b id="wStart">10 000 €</b></div>
          <div class="wealth-row"><span>Investi (en position)</span><b id="wInv">0 €</b></div>
          <div class="wealth-row"><span>Disponible</span><b id="wFree">10 000 €</b></div>
          <div class="deploy"><i id="wBar" style="width:0%"></i></div>
          <div class="wealth-row" style="padding-top:5px">
            <span id="wDeployT">0 % du patrimoine engagé</span></div>
        </div>
        <div>
          <div class="pad-lbl">Type d'ordre</div>
          <div class="seg" id="xOType" style="width:100%">
            <button data-ot="market" class="on" style="flex:1">Marché</button>
            <button data-ot="limit" style="flex:1">Limite</button>
          </div>
        </div>
        <div id="xLimitWrap" style="display:none">
          <div class="pad-lbl">Prix limite</div>
          <input type="number" id="xLimit" step="0.01">
        </div>
        <div>
          <div class="pad-lbl">Quantité</div>
          <input type="number" id="xQty" value="100" step="10" min="1">
        </div>
        <div style="display:flex;gap:8px">
          <label class="chk"><input type="checkbox" id="xUseSL" checked>Stop</label>
          <input type="number" id="xSL" step="0.01" style="flex:1">
        </div>
        <div style="display:flex;gap:8px">
          <label class="chk"><input type="checkbox" id="xUseTP" checked>Cible</label>
          <input type="number" id="xTP" step="0.01" style="flex:1">
        </div>
        <div class="term-stat" id="xRisk" style="line-height:1.6"></div>
        <div style="display:flex;gap:8px">
          <button class="btn g" id="xBuy" style="flex:1;padding:12px 0">ACHETER</button>
          <button class="btn r" id="xSell" style="flex:1;padding:12px 0">VENDRE</button>
        </div>
        <button class="btn ghost" id="xFlat" style="width:100%">Tout clôturer</button>

        <div>
          <div class="pad-lbl">Position</div>
          <table class="tbl"><tbody id="xPosTbl"></tbody></table>
        </div>
        <div>
          <div class="pad-lbl">Ordres en attente</div>
          <table class="tbl"><tbody id="xOrdTbl"></tbody></table>
        </div>
        <div>
          <div class="pad-lbl">Compte</div>
          <table class="tbl"><tbody id="xAcct"></tbody></table>
        </div>
        <div>
          <div class="pad-lbl">Dernières exécutions</div>
          <table class="tbl"><tbody id="xFills"></tbody></table>
        </div>
      </div>
    </div>
  </section>

  </main>
</div>
<div id="toast"></div>

<script>
/* ===== Données historiques réelles embarquées (AAPL journalier 2015-2017) ===== */
const AAPL_DATA=[[127.489998,128.880005,126.919998,127.830002,63152],[127.629997,128.779999,127.449997,128.720001,44892],[128.479996,129.029999,128.330002,128.449997,37362],[128.619995,129.5,128.050003,129.5,48948],[130.020004,133,129.660004,133,70974],[132.940002,133.600006,131.169998,132.169998,69228],[131.559998,131.600006,128.149994,128.789993,74712],[128.789993,130.869995,126.610001,130.419998,91288],[130,130.570007,128.240005,128.460007,62015],[129.25,130.279999,128.300003,129.089996,48097],[128.960007,129.520004,128.089996,129.360001,37816],[129.100006,129.559998,128.320007,128.539993,31666],[128.580002,128.75,125.760002,126.410004,56517],[128.399994,129.369995,126.260002,126.599998,72842],[127.959999,129.570007,125.059998,127.139999,88529],[126.410004,127.220001,123.800003,124.510002,68857],[124.75,124.769997,122.110001,122.239998,68939],[122.309998,124.900002,121.629997,124.449997,48363],[124.400002,125.400002,122.580002,123.589996,51827],[123.879997,124.949997,122.870003,124.949997,35874],[125.900002,127.32,125.650002,127.040001,51023],[127,129.160004,126.370003,128.470001,65271],[128.75,129.25,127.400002,127.5,45810],[128.25,128.399994,125.160004,125.900002,68695],[127.120003,127.849998,126.519997,127.209999,37710],[127.230003,128.039993,126.559998,126.690002,32842],[126.540001,126.82,123.379997,123.379997,51655],[122.760002,124.879997,122.599998,124.239998,47573],[124.57,124.699997,122.910004,123.25,39546],[124.050003,126.400002,124,126.370003,47100],[126.089996,126.489998,124.360001,124.43,42091],[124.82,125.120003,123.099998,124.25,40621],[125.029999,125.559998,124.190002,125.32,32220],[124.470001,127.510002,124.330002,127.349998,37194],[127.639999,128.119995,125.980003,126.010002,35012],[125.849998,126.400002,124.970001,125.599998,37329],[125.849998,126.580002,124.660004,126.559998,32484],[125.949997,127.209999,125.260002,127.099998,40188],[128.369995,128.570007,126.610001,126.849998,36365],[127,127.290001,125.910004,126.300003,25525],[126.410004,127.129997,126.010002,126.779999,28970],[126.279999,127.099998,126.110001,126.169998,28369],[125.550003,126.139999,124.459999,124.75,51957],[125.57,128.119995,125.169998,127.599998,47054],[128.100006,128.199997,126.669998,126.910004,32435],[126.989998,128.869995,126.32,128.619995,37655],[128.300003,130.419998,128.139999,129.669998,45771],[130.490005,130.630005,129.229996,130.279999,44526],[132.309998,133.130005,131.149994,132.649994,96954],[134.460007,134.539993,129.570007,130.559998,118924],[130.160004,131.589996,128.300003,128.639999,63386],[128.639999,128.639999,124.580002,125.150002,83195],[126.099998,130.130005,125.300003,128.949997,58513],[129.5,130.570007,128.259995,128.699997,50988],[128.149994,128.449997,125.779999,125.800003,49271],[126.559998,126.75,123.360001,125.010002,72141],[124.769997,126.080002,124.019997,125.260002,43941],[126.68,127.620003,126.110001,127.620003,55550],[127.389999,127.559998,125.629997,126.32,42036],[125.599998,126.879997,124.82,125.870003,48160],[126.150002,127.190002,125.870003,126.010002,34694],[127.410004,128.949997,127.160004,128.949997,45204],[129.070007,129.490005,128.210007,128.770004,38208],[128.380005,130.720001,128.360001,130.190002,50883],[130.690002,130.880005,129.639999,130.070007,44633],[130,130.979996,129.339996,130.059998,36455],[130.070007,131.630005,129.830002,131.389999,39730],[131.600006,132.970001,131.399994,132.539993,45596],[132.600006,132.910004,129.119995,129.619995,70698],[130.339996,132.259995,130.050003,132.039993,45833],[131.860001,131.949997,131.100006,131.779999,30733],[131.229996,131.449997,129.899994,130.279999,50885],[130.279999,131.389999,130.050003,130.539993,32113],[129.860001,130.660004,129.320007,129.960007,33668],[130.660004,130.940002,129.899994,130.119995,30889],[129.580002,130.580002,128.910004,129.360001,38450],[129.5,129.690002,128.360001,128.649994,35627],[128.899994,129.210007,126.830002,127.800003,52675],[126.699997,128.080002,125.620003,127.419998,56075],[127.919998,129.339996,127.849998,128.880005,39087],[129.179993,130.179993,128.479996,128.589996,35391],[128.190002,128.330002,127.110001,127.169998,36886],[126.099998,127.239998,125.709999,126.919998,43989],[127.029999,127.849998,126.370003,127.599998,31494],[127.720001,127.879997,126.739998,127.300003,32918],[127.230003,128.309998,127.220001,127.879997,35407],[127.709999,127.82,126.400002,126.599998,54717],[127.489998,128.059998,127.080002,127.610001,34039],[127.480003,127.610001,126.879997,127.029999,30269],[127.209999,129.800003,127.120003,128.110001,55281],[128.860001,129.199997,127.5,127.5,31938],[127.669998,127.989998,126.510002,126.75,44067],[125.459999,126.470001,124.480003,124.529999,49161],[125.57,126.120003,124.860001,125.43,44371],[126.900002,126.940002,125.989998,126.599998,30239],[126.43,126.690002,125.769997,126.440002,27211],[124.940002,126.230003,124.849998,126,28060],[125.889999,126.150002,123.769997,125.690002,46947],[124.480003,124.639999,122.540001,122.57,60762],[123.849998,124.059998,119.220001,120.07,77822],[121.940002,123.849998,121.209999,123.279999,61355],[125.029999,125.760002,124.32,125.660004,41441],[126.040001,126.370003,125.040001,125.610001,31768],[125.720001,127.150002,125.580002,126.82,33649],[127.739998,128.570007,127.349998,128.509995,36222],[129.080002,129.619995,128.309998,129.619995,46165],[130.970001,132.970001,130.699997,132.070007,58900],[132.850006,132.919998,130.320007,130.75,76756],[121.989998,125.5,121.989998,125.220001,115451],[126.199997,127.089996,125.059998,125.160004,51000],[125.32,125.739998,123.900002,124.5,42162],[123.089996,123.610001,122.120003,122.769997,44456],[123.379997,123.910004,122.550003,123.379997,33618],[123.150002,123.5,122.269997,122.989998,37012],[122.32,122.57,121.709999,122.370003,33628],[122.599998,122.639999,120.910004,121.300003,42885],[121.5,122.57,117.519997,118.440002,69976],[117.419998,117.699997,113.25,114.639999,124139],[112.949997,117.440002,112.099998,115.400002,99313],[115.970001,116.5,114.120003,115.129997,52903],[114.580002,116.25,114.5,115.519997,38670],[116.529999,119.989998,116.529999,119.720001,54952],[117.809998,118.18,113.330002,113.489998,97083],[112.529999,115.419998,109.629997,115.239998,101218],[116.040001,116.400002,114.540001,115.150002,48536],[114.32,116.309998,114.010002,115.959999,42930],[116.040001,117.650002,115.5,117.160004,40885],[116.43,117.440002,116.010002,116.5,34561],[116.099998,116.519997,114.68,115.010002,47446],[114.080002,114.349998,111.629997,112.650002,68502],[110.43,111.900002,105.650002,105.760002,128276],[94.870003,108.800003,92,103.120003,162206],[111.110001,111.110001,103.5,103.739998,103602],[107.089996,109.889999,105.050003,109.690002,96775],[112.230003,113.239998,110.019997,112.919998,84616],[112.169998,113.309998,111.540001,113.290001,53164],[112.029999,114.529999,112,112.760002,56229],[110.150002,111.879997,107.360001,107.720001,76846],[110.230003,112.339996,109.129997,112.339996,61889],[112.489998,112.779999,110.040001,110.370003,53234],[108.970001,110.449997,108.510002,109.269997,49996],[111.75,112.559998,110.32,112.309998,54844],[113.760002,114.019997,109.769997,110.150002,85011],[110.269997,113.279999,109.900002,112.57,62893],[111.790001,114.209999,111.760002,114.209999,49916],[116.580002,116.889999,114.860001,115.309998,58363],[115.93,116.529999,114.419998,116.279999,43341],[116.25,116.540001,115.440002,116.410004,37174],[115.660004,116.489998,113.720001,113.919998,64113],[112.209999,114.300003,111.870003,113.449997,74285],[113.669998,115.370003,113.660004,115.209999,50222],[113.379997,114.18,112.519997,113.400002,50346],[113.629997,114.720001,113.300003,114.32,35757],[113.25,115.5,112.370003,115,50220],[116.440002,116.690002,114.019997,114.709999,56152],[113.849998,114.57,112.440002,112.440002,52109],[112.830002,113.510002,107.860001,109.059998,73365],[110.169998,111.540001,108.730003,110.300003,66473],[109.07,109.620003,107.309998,109.580002,63929],[108.010002,111.010002,107.550003,110.379997,58020],[109.879997,111.370003,109.07,110.779999,52065],[110.629997,111.739998,109.769997,111.309998,48197],[111.739998,111.769997,109.410004,110.779999,46766],[110.190002,110.190002,108.209999,109.5,61980],[110,112.279999,109.489998,112.120003,52766],[112.730003,112.75,111.440002,111.599998,30467],[110.82,112.449997,110.68,111.790001,33049],[111.290001,111.519997,109.559998,110.209999,44462],[110.93,112.099998,110.489998,111.860001,37674],[111.779999,112,110.529999,111.040001,39233],[110.800003,111.75,110.110001,111.730003,29759],[111.339996,114.169998,110.82,113.769997,48779],[114,115.580002,113.699997,113.760002,41795],[114.330002,115.5,114.099998,115.5,41654],[116.699997,119.230003,116.330002,119.080002,59367],[118.080002,118.129997,114.919998,115.279999,66334],[115.400002,116.540001,113.989998,114.550003,69884],[116.93,119.300003,116.059998,119.269997,85551],[118.699997,120.690002,118.269997,120.529999,51227],[120.989998,121.220001,119.449997,119.5,49365],[120.800003,121.360001,119.610001,121.18,32203],[120.790001,123.489998,120.699997,122.57,45519],[123.129997,123.82,121.620003,122,44886],[121.849998,122.690002,120.18,120.919998,39553],[121.110001,121.809998,120.620003,121.059998,33042],[120.959999,121.809998,120.050003,120.57,33871],[116.900002,118.07,116.059998,116.769997,59128],[116.370003,117.419998,115.209999,116.110001,45218],[116.260002,116.82,115.650002,115.720001,32526],[115.199997,115.57,112.269997,112.339996,45812],[111.379997,114.239998,111,114.18,38107],[114.919998,115.050003,113.32,113.690002,27617],[115.760002,117.489998,115.5,117.290001,46675],[117.639999,119.75,116.760002,118.779999,43296],[119.199997,119.919998,118.849998,119.300003,34287],[119.269997,119.730003,117.339996,117.75,32483],[117.330002,119.349998,117.120003,118.879997,42803],[119.209999,119.230003,117.919998,118.029999,21388],[118.290001,118.410004,117.599998,117.809998,13046],[117.989998,119.410004,117.75,118.300003,39180],[118.75,118.809998,116.860001,117.339996,34852],[117.339996,118.110001,116.080002,116.279999,33387],[116.550003,116.790001,114.220001,115.199997,41570],[115.290001,119.25,115.110001,119.029999,57777],[118.980003,119.860001,117.809998,118.279999,32084],[117.519997,118.599998,116.860001,118.230003,34310],[117.639999,117.690002,115.080002,115.620003,46361],[116.040001,116.940002,115.510002,116.169998,29104],[115.190002,115.389999,112.849998,113.18,46886],[112.18,112.68,109.790001,112.480003,64319],[111.940002,112.800003,110.349998,110.489998,53323],[111.07,111.989998,108.800003,111.339996,56239],[112.019997,112.25,108.980003,108.980003,44773],[108.910004,109.519997,105.809998,106.029999,96453],[107.279999,107.370003,105.57,107.330002,47591],[107.400002,107.720001,106.449997,107.230003,32789],[107.269997,108.849998,107.199997,108.610001,32657],[109,109,107.949997,108.029999,13570],[107.589996,107.690002,106.18,106.82,26704],[106.959999,109.43,106.860001,108.739998,30931],[108.580002,108.699997,107.18,107.32,25214],[107.010002,107.029999,104.82,105.260002,40635],[102.610001,105.370003,102,105.349998,67649],[105.75,105.849998,102.410004,102.709999,55791],[100.559998,102.370003,99.870003,100.699997,68457],[98.68,100.129997,96.43,96.449997,81094],[98.550003,99.110001,96.760002,96.959999,70798],[98.970001,99.059998,97.339996,98.529999,49739],[100.550003,100.690002,98.839996,99.959999,49154],[100.32,101.190002,97.300003,97.389999,62440],[97.959999,100.480003,95.739998,99.519997,63170],[96.199997,97.709999,95.360001,97.129997,79010],[98.410004,98.650002,95.5,96.660004,53088],[95.099998,98.190002,93.419998,96.790001,72334],[97.059998,97.879997,94.940002,96.300003,52162],[98.629997,101.459999,98.370003,101.419998,65801],[101.519997,101.529999,99.209999,99.440002,51795],[99.93,100.879997,98.07,99.989998,75077],[96.040001,96.629997,93.339996,93.419998,133370],[93.790001,94.519997,92.389999,94.089996,55679],[94.790001,97.339996,94.349998,97.339996,64417],[96.470001,96.709999,95.400002,96.43,40944],[95.419998,96.040001,94.279999,94.480003,37357],[95,96.839996,94.080002,96.349998,45964],[95.860001,97.330002,95.190002,96.599998,46472],[96.519997,96.919998,93.690002,94.019997,46418],[93.129997,95.699997,93.040001,95.010002,54021],[94.290001,95.940002,93.93,94.989998,44331],[95.919998,96.349998,94.099998,94.269997,42344],[93.790001,94.720001,92.589996,93.699997,50075],[94.190002,94.5,93.010002,93.989998,40351],[95.019997,96.849998,94.610001,96.639999,49058],[96.669998,98.209999,96.150002,98.120003,44863],[98.839996,98.889999,96.089996,96.260002,39021],[96,96.760002,95.800003,96.040001,35374],[96.309998,96.900002,95.919998,96.879997,34281],[96.400002,96.5,94.550003,94.690002,31943],[93.980003,96.379997,93.32,96.099998,36256],[96.050003,96.760002,95.25,96.760002,27583],[97.199997,98.019997,96.580002,96.910004,28991],[96.860001,98.230003,96.650002,96.690002,35216],[97.650002,100.769997,97.419998,100.529999,50407],[100.510002,100.889999,99.639999,100.75,33170],[100.580002,101.709999,100.449997,101.5,36956],[102.370003,103.75,101.370003,103.010002,46055],[102.389999,102.830002,100.959999,101.870003,35829],[100.779999,101.760002,100.400002,101.029999,31562],[101.309998,101.580002,100.269997,101.120003,27202],[101.410004,102.239998,100.150002,101.169998,33514],[102.239998,102.279999,101.5,102.260002,27408],[101.910004,102.910004,101.779999,102.519997,25076],[103.959999,105.18,103.849998,104.580002,40068],[104.610001,106.309998,104.589996,105.970001,38304],[105.519997,106.470001,104.959999,105.800003,34421],[106.339996,106.5,105.190002,105.919998,44205],[105.93,107.650002,105.139999,105.910004,35503],[105.25,107.290001,105.209999,106.720001,32444],[106.480003,107.07,105.900002,106.129997,25704],[105.470001,106.25,104.889999,105.669998,26133],[106,106.190002,105.059998,105.190002,19411],[104.889999,107.790001,104.879997,107.68,31190],[108.650002,110.419998,108.599998,109.559998,45601],[109.720001,109.900002,108.879997,108.989998,25888],[108.779999,110,108.199997,109.989998,25874],[110.419998,112.190002,110.269997,111.120003,37356],[109.510002,110.730003,109.419998,109.809998,26579],[110.230003,110.980003,109.199997,110.959999,26404],[109.949997,110.419998,108.120003,108.540001,31802],[108.910004,109.769997,108.169998,108.660004,23582],[108.970001,110.610001,108.830002,109.019997,29408],[109.339996,110.5,108.660004,110.440002,27232],[110.800003,112.339996,110.800003,112.040001,33257],[111.620003,112.389999,111.330002,112.099998,25474],[112.110001,112.300003,109.730003,109.849998,46939],[108.889999,108.949997,106.940002,107.480003,60834],[107.879997,108,106.230003,106.910004,32385],[106.639999,108.089996,106.059998,107.129997,30611],[106.93,106.93,105.519997,105.970001,31553],[105.010002,106.480003,104.620003,105.68,33683],[105,105.650002,104.510002,105.080002,28032],[103.910004,105.300003,103.910004,104.349998,56016],[96,98.709999,95.68,97.82,114602],[97.610001,97.879997,94.25,94.830002,82243],[93.989998,94.720001,92.510002,93.739998,68532],[93.970001,94.080002,92.400002,93.639999,48160],[94.199997,95.739998,93.68,95.18,56831],[95.199997,95.900002,93.82,94.190002,41026],[94,94.07,92.68,93.239998,35891],[93.370003,93.449997,91.849998,92.720001,43458],[93,93.769997,92.589996,92.790001,32936],[93.330002,93.57,92.110001,93.419998,33687],[93.480003,93.57,92.459999,92.510002,28719],[92.720001,92.779999,89.470001,90.339996,76315],[90,91.669998,90,90.519997,44393],[92.389999,94.389999,91.650002,93.879997,61260],[94.550003,94.699997,93.010002,93.489998,46917],[94.160004,95.209999,93.889999,94.559998,42062],[94.639999,94.639999,93.57,94.199997,30442],[94.639999,95.43,94.519997,95.220001,32026],[95.870003,97.190002,95.669998,96.43,38019],[97.220001,98.089996,96.839996,97.900002,35140],[98.669998,99.739998,98.110001,99.620003,38169],[99.68,100.730003,98.639999,100.410004,56331],[99.440002,100.470001,99.25,100.349998,36230],[99.599998,100.400002,98.82,99.860001,42307],[99.019997,99.540001,98.330002,98.459999,29173],[97.599998,97.839996,96.629997,97.720001,40192],[97.790001,98.269997,97.449997,97.919998,28063],[97.989998,101.889999,97.550003,98.629997,23293],[99.25,99.870003,98.959999,99.029999,22410],[99.019997,99.559998,98.68,98.940002,20848],[98.5,99.989998,98.459999,99.650002,26601],[98.529999,99.349998,98.480003,98.830002,31713],[98.690002,99.120003,97.099998,97.339996,38021],[97.32,98.480003,96.75,97.459999,31932],[97.82,98.410004,97.029999,97.139999,29445],[96.449997,97.75,96.07,97.550003,31327],[96.620003,96.650002,95.300003,95.330002,61008],[96,96.57,95.029999,95.099998,34412],[94.940002,96.349998,94.68,95.910004,35546],[96.25,96.889999,95.349998,95.550003,29219],[95.940002,96.290001,95.25,96.099998,32240],[92.910004,94.660004,92.650002,93.400002,75311],[93,93.050003,91.5,92.040001,45490],[92.900002,93.660004,92.139999,93.589996,40445],[93.970001,94.550003,93.629997,94.400002,36531],[94.440002,95.769997,94.300003,95.599998,35836],[95.489998,96.470001,95.330002,95.889999,26027],[95.389999,95.400002,94.459999,94.989998,27705],[94.599998,95.660004,94.370003,95.529999,30949],[95.699997,96.5,95.620003,95.940002,25140],[96.489998,96.889999,96.050003,96.68,28912],[96.75,97.650002,96.730003,96.980003,23795],[97.169998,97.699997,97.120003,97.419998,24168],[97.410004,97.669998,96.839996,96.870003,25892],[97.389999,98.989998,97.32,98.790001,38919],[98.919998,99.300003,98.5,98.779999,30137],[98.699997,100.129997,98.599998,99.830002,36494],[99.559998,100,99.339996,99.870003,23780],[100,100.459999,99.739998,99.959999,26276],[99.830002,101,99.129997,99.43,32702],[99.260002,99.300003,98.309998,98.660004,28314],[98.25,98.839996,96.919998,97.339996,40383],[96.82,97.970001,96.419998,96.669998,56240],[104.269997,104.349998,102.75,102.949997,92345],[102.830002,104.449997,102.82,104.339996,39870],[104.190002,104.550003,103.68,104.209999,27734],[104.410004,106.150002,104.410004,106.050003,38168],[106.050003,106.07,104,104.480003,33817],[104.809998,105.839996,104.769997,105.790001,30203],[105.580002,106,105.279999,105.870003,27409],[106.269997,107.650002,106.18,107.480003,40553],[107.519997,108.370003,107.160004,108.370003,28037],[108.230003,108.940002,108.010002,108.809998,26315],[108.709999,108.900002,107.760002,108,24009],[108.519997,108.93,107.849998,107.93,27485],[107.779999,108.440002,107.779999,108.18,18660],[108.139999,109.540001,108.080002,109.480003,25868],[109.629997,110.230003,109.209999,109.379997,33794],[109.099998,109.370003,108.339996,109.220001,25356],[109.230003,109.599998,109.019997,109.080002,21985],[108.769997,109.690002,108.360001,109.360001,25368],[108.860001,109.099998,107.849998,108.510002,25820],[108.589996,109.32,108.529999,108.849998,21258],[108.57,108.75,107.68,108.029999,23675],[107.389999,107.879997,106.68,107.57,25086],[107.410004,107.949997,106.309998,106.940002,27766],[106.620003,107.440002,106.290001,106.82,24970],[105.800003,106.5,105.5,106,24864],[105.660004,106.57,105.639999,106.099998,29662],[106.139999,106.800003,105.620003,106.730003,26702],[107.699997,108,106.82,107.730003,26803],[107.900002,108.300003,107.510002,107.699997,26880],[107.830002,108.760002,107.07,108.360001,42364],[107.25,107.269997,105.239998,105.519997,53002],[104.639999,105.720001,103.129997,103.129997,46557],[102.650002,105.720001,102.529999,105.440002,45293],[107.510002,108.790001,107.239998,107.949997,62176],[108.730003,113.029999,108.599998,111.769997,110889],[113.860001,115.730003,113.489998,115.57,89984],[115.120003,116.129997,114.040001,114.919998,79887],[115.190002,116.18,113.25,113.580002,47023],[113.050003,114.120003,112.510002,113.57,34514],[113.849998,113.989998,112.440002,113.550003,36003],[114.349998,114.940002,114,114.620003,31074],[114.419998,114.790001,111.550003,112.709999,52481],[111.639999,113.389999,111.550003,112.879997,29869],[113,113.18,112.339996,113.089996,24607],[113.690002,114.639999,113.43,113.949997,29641],[113.160004,113.800003,111.800003,112.18,35887],[112.459999,113.370003,111.800003,113.050003,36379],[112.709999,113.050003,112.279999,112.519997,21702],[113.059998,114.309998,112.629997,113,29737],[113.400002,113.660004,112.690002,113.050003,21453],[113.699997,114.339996,113.129997,113.889999,28779],[114.309998,114.559998,113.510002,114.059998,24358],[115.019997,116.75,114.720001,116.050003,36236],[117.699997,118.690002,116.199997,116.300003,64041],[117.349998,117.980003,116.75,117.339996,37587],[116.790001,117.440002,115.720001,116.980003,35192],[117.879997,118.169998,117.129997,117.629997,35652],[117.330002,117.839996,116.779999,117.550003,23625],[118.18,118.209999,117.449997,117.470001,24554],[117.25,117.760002,113.800003,117.120003,20035],[116.860001,117.379997,116.330002,117.059998,24126],[116.809998,116.910004,116.279999,116.599998,23193],[117.099998,117.739998,117,117.650002,23539],[117.949997,118.360001,117.309998,118.25,48129],[114.309998,115.699997,113.309998,115.589996,66134],[115.389999,115.860001,114.099998,114.480003,34562],[113.870003,115.209999,113.449997,113.720001,37862],[113.650002,114.230003,113.199997,113.540001,26419],[113.459999,113.769997,110.529999,111.489998,43826],[111.400002,112.349998,111.230003,111.589996,28332],[110.980003,111.459999,109.550003,109.830002,26933],[108.529999,110.25,108.110001,108.839996,30837],[110.080002,110.510002,109.459999,110.410004,32560],[110.309998,111.720001,109.699997,111.059998,24055],[109.879997,111.32,108.050003,110.879997,59176],[111.089996,111.089996,105.830002,107.790001,57135],[107.120003,108.870003,106.550003,108.43,34144],[107.709999,107.809998,104.080002,105.709999,51176],[106.57,107.68,106.160004,107.110001,32265],[106.699997,110.230003,106.599998,109.989998,58841],[109.809998,110.349998,108.830002,109.949997,27632],[109.720001,110.540001,109.660004,110.059998,28429],[110.120003,111.989998,110.010002,111.730003,29265],[111.949997,112.419998,111.400002,111.800003,25966],[111.360001,111.510002,110.330002,111.230003,27426],[111.129997,111.870003,110.949997,111.790001,11476],[111.43,112.470001,111.389999,111.57,27194],[110.779999,112.029999,110.07,111.459999,28529],[111.599998,112.199997,110.269997,110.519997,36162],[110.370003,110.940002,109.029999,109.489998,37087],[109.169998,110.089996,108.849998,109.900002,26528],[110,110.029999,108.25,109.110001,34325],[109.5,110.360001,109.190002,109.949997,26196],[109.260002,111.190002,109.160004,111.029999,29999],[110.860001,112.43,110.599998,112.120003,27068],[112.309998,114.699997,112.309998,113.949997,34403],[113.290001,115,112.489998,113.300003,26374],[113.839996,115.919998,113.75,115.190002,43734],[115.040001,116.199997,114.980003,115.190002,34032],[115.379997,116.730003,115.230003,115.82,46525],[116.470001,116.5,115.650002,115.970001,44351],[115.800003,117.379997,115.75,116.639999,27779],[116.739998,117.5,116.68,116.949997,21425],[116.800003,117.400002,116.779999,117.059998,23783],[116.349998,116.510002,115.639999,116.290001,26086],[115.589996,116.519997,115.589996,116.519997,14250],[116.519997,117.800003,116.489998,117.260002,18297],[117.519997,118.019997,116.199997,116.760002,20906],[116.449997,117.110001,116.400002,116.730003,15040],[116.650002,117.199997,115.43,115.82,30586],[115.800003,116.330002,114.760002,116.150002,28782],[115.849998,116.510002,115.75,116.019997,21118],[115.919998,116.860001,115.809998,116.610001,22194],[116.779999,118.160004,116.470001,117.910004,31752],[117.949997,119.43,117.940002,118.989998,33388],[118.769997,119.379997,118.300003,119.110001,24462],[118.739998,119.93,118.599998,119.75,27589],[118.900002,119.300003,118.209999,119.25,27086],[119.110001,119.620003,118.809998,119.040001,26112],[118.339996,120.239998,118.220001,120,34440],[120,120.5,119.709999,119.989998,23713],[119.400002,120.089996,119.370003,119.779999,25597],[120.449997,120.449997,119.730003,120,32598],[120,120.809998,119.769997,120.080002,22050],[119.550003,120.099998,119.5,119.970001,23211],[120.419998,122.099998,120.279999,121.879997,32378],[121.669998,122.440002,121.599998,121.940002,26338],[122.139999,122.349998,121.599998,121.949997,20563],[120.93,121.629997,120.660004,121.629997,30378],[121.150002,121.389999,120.620003,121.349998,49201],[127.029999,130.490005,127.010002,128.75,111985],[127.980003,129.389999,127.779999,128.529999,33710],[128.309998,129.190002,128.160004,129.080002,24507],[129.130005,130.5,128.899994,130.289993,26846],[130.539993,132.089996,130.449997,131.529999,38184],[131.350006,132.220001,131.220001,132.039993,23004],[131.649994,132.449997,131.119995,132.419998,28350],[132.460007,132.940002,132.050003,132.119995,20066],[133.080002,133.820007,132.75,133.289993,23035],[133.470001,135.089996,133.25,135.020004,32816],[135.520004,136.270004,134.619995,135.509995,35502],[135.669998,135.899994,134.839996,135.350006,22118]];
const AAPL_START="2015-02-17";
const AAPL_END="2017-02-16";

'use strict';
/* ============================================================
   THE TRADER PROJECT — moteur
   Organisation :
   §1 Utilitaires (maths, aléatoire, son, dessin)
   §2 Navigation
   §3 Salle des marchés
   §4 Pourquoi un prix monte
   §5 Les pièges
   §6 Le vrai trading
   §7 Psychologie
   §8 Ton plan
   §9 Défi ultime
   §10 Boucle d'animation unique (une seule rAF pour tout)
   ============================================================ */

/* ─────────── §1 UTILITAIRES ─────────── */

const $  = s => document.querySelector(s);
const $$ = s => [...document.querySelectorAll(s)];
const clamp = (v,a,b) => Math.min(b, Math.max(a, v));
const lerp  = (a,b,t) => a + (b-a)*t;
const fmt   = (n,d=2) => n.toLocaleString('fr-FR',{minimumFractionDigits:d,maximumFractionDigits:d});
const money = n => Math.round(n).toLocaleString('fr-FR') + ' €';

/** Loi normale (Box–Muller) — sert à générer les rendements. */
function gauss(){
  let u=0,v=0;
  while(!u) u=Math.random();
  while(!v) v=Math.random();
  return Math.sqrt(-2*Math.log(u)) * Math.cos(2*Math.PI*v);
}

/* --- Son : oscillateurs WebAudio, aucun fichier externe --- */
const Sound = {
  on:false, ctx:null,
  init(){ if(!this.ctx) this.ctx = new (window.AudioContext||window.webkitAudioContext)(); },
  /** Bip court. type: 'click' | 'up' | 'down' | 'win' | 'lose' */
  play(type){
    if(!this.on) return;
    this.init();
    const c = this.ctx, t = c.currentTime;
    const o = c.createOscillator(), g = c.createGain();
    o.connect(g); g.connect(c.destination);
    const BANK = {
      click:[520, 620, .04, .05, 'sine'],
      up:   [440, 880, .10, .06, 'triangle'],
      down: [400, 180, .12, .06, 'triangle'],
      win:  [660,1320, .20, .07, 'sine'],
      lose: [260,  90, .28, .08, 'sawtooth'],
      tick: [900, 900, .02, .02, 'square']
    };
    const P = BANK[type] || BANK.click;
    o.type = P[4];
    o.frequency.setValueAtTime(P[0], t);
    o.frequency.exponentialRampToValueAtTime(P[1], t+P[2]);
    g.gain.setValueAtTime(P[3], t);
    g.gain.exponentialRampToValueAtTime(.0001, t+P[2]);
    o.start(t); o.stop(t+P[2]+.02);
  }
};
$('#sound').onclick = e => {
  Sound.on = !Sound.on;
  e.currentTarget.classList.toggle('on', Sound.on);
  if(Sound.on){ Sound.init(); Sound.play('click'); }
};

/** Toast discret en bas de l'écran. */
let toastT;
function toast(msg){
  const t = $('#toast');
  t.textContent = msg; t.classList.add('on');
  clearTimeout(toastT);
  toastT = setTimeout(()=>t.classList.remove('on'), 2600);
}

/* --- Dessin : helpers canvas partagés par tous les graphiques --- */

/** Ajuste la résolution du canvas au devicePixelRatio. Retourne {ctx,w,h}. */
/**
 * Ajuste la résolution du canvas au devicePixelRatio. Retourne {ctx,w,h}.
 *
 * Trois pièges évités ici, et c'est ce qui rend le trait net :
 *  1. On lit la taille d'AFFICHAGE (CSS), jamais cv.height — cv.height est le
 *     buffer, déjà multiplié par le dpr. Le relire ferait grossir le canvas à
 *     chaque frame (230 → 690 → 2070) et l'image serait rééchantillonnée.
 *  2. On fixe explicitement la taille CSS, sinon buffer et affichage divergent
 *     et le navigateur étire l'image (= flou).
 *  3. On arrondit le buffer à l'entier : un buffer fractionnaire (1401.5 px)
 *     place chaque trait à cheval sur deux pixels physiques.
 */
function fitCanvas(cv){
  const dpr = window.devicePixelRatio || 1;
  const r = cv.getBoundingClientRect();

  // Taille d'affichage en CSS px. L'attribut `height` de la balise ne sert que
  // de valeur initiale, avant que le layout ne soit calculé.
  let w = r.width || cv.clientWidth;
  let h = r.height || cv.clientHeight;
  if(!h) h = +cv.getAttribute('height') || 150;
  if(!w) w = +cv.getAttribute('width') || 300;
  w = Math.max(1, w); h = Math.max(1, h);

  // Le buffer doit être un nombre ENTIER de pixels physiques.
  const bw = Math.round(w*dpr), bh = Math.round(h*dpr);
  if(cv.width !== bw || cv.height !== bh){
    cv.width = bw; cv.height = bh;
  }
  const ctx = cv.getContext('2d');
  // On repasse en coordonnées CSS : le code de dessin raisonne en px logiques.
  ctx.setTransform(bw/w, 0, 0, bh/h, 0, 0);
  ctx.clearRect(0, 0, w, h);
  return {ctx, w, h};
}

/**
 * Aligne une coordonnée sur la grille de pixels physiques.
 * Un trait de 1px tracé sur un entier s'étale sur DEUX demi-pixels (gris flou) ;
 * décalé d'un demi-pixel, il tombe pile sur un pixel (net).
 */
function crisp(v, lineWidth=1){
  const dpr = window.devicePixelRatio || 1;
  const half = (Math.round(lineWidth*dpr) % 2) ? .5/dpr : 0;
  return Math.round(v*dpr)/dpr + half;
}

/** Grille horizontale légère. */
function grid(ctx,w,h,pad,rows=4){
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  for(let i=0;i<=rows;i++){
    const y = crisp(pad + (h-pad*2)*i/rows);
    ctx.beginPath(); ctx.moveTo(0,y); ctx.lineTo(w,y); ctx.stroke();
  }
}

/**
 * Grille + axes chiffrés. `gutter` réserve la place des étiquettes à gauche.
 * fmtY : fonction de formatage des valeurs de l'axe vertical.
 * Retourne la largeur utile du tracé.
 */
function axes(ctx, w, h, pad, gutter, mn, mx, fmtY, rows=4){
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  ctx.font='9px ui-monospace,monospace';
  ctx.fillStyle='rgba(114,134,168,.75)';
  ctx.textBaseline='middle';
  for(let i=0;i<=rows;i++){
    const y = pad + (h-pad*2)*i/rows;
    ctx.beginPath(); ctx.moveTo(gutter,crisp(y)); ctx.lineTo(w,crisp(y)); ctx.stroke();
    const v = mx - (mx-mn)*i/rows;
    ctx.textAlign='right';
    ctx.fillText(fmtY(v), gutter-6, Math.round(y));
  }
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';
  return w - gutter;
}

/**
 * Trace une courbe LISSÉE (spline de Catmull-Rom → Bézier).
 * C'est ce qui distingue un graphique pro d'une ligne brisée.
 * opts identiques à drawLine + {gutter}
 */
function drawSmooth(ctx, data, w, h, opts={}){
  if(data.length<2) return;
  const pad = opts.pad ?? 10, gut = opts.gutter ?? 0;
  const mn = opts.min ?? Math.min(...data), mx = opts.max ?? Math.max(...data);
  const rg = (mx-mn)||1;
  const iw = w - gut;
  const X = i => gut + (i/(data.length-1))*iw;
  const Y = v => h-pad - ((clamp(v,mn,mx)-mn)/rg)*(h-pad*2);
  const col = opts.color || '#22E0FF';
  const tension = opts.tension ?? .5;

  // Construit le chemin lissé une seule fois, réutilisé pour le remplissage et le trait.
  const path = new Path2D();
  path.moveTo(X(0), Y(data[0]));
  for(let i=0;i<data.length-1;i++){
    const p0 = data[Math.max(0,i-1)], p1 = data[i],
          p2 = data[i+1], p3 = data[Math.min(data.length-1,i+2)];
    const cp1x = X(i) + (X(i+1)-X(i))/6*tension*2;
    const cp1y = Y(p1) + (Y(p2)-Y(p0))/6*tension;
    const cp2x = X(i+1) - (X(i+1)-X(i))/6*tension*2;
    const cp2y = Y(p2) - (Y(p3)-Y(p1))/6*tension;
    path.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, X(i+1), Y(p2));
  }

  if(opts.fill !== false){
    const fillPath = new Path2D(path);
    fillPath.lineTo(X(data.length-1), h);
    fillPath.lineTo(X(0), h);
    fillPath.closePath();
    const g = ctx.createLinearGradient(0,0,0,h);
    g.addColorStop(0, col+'40'); g.addColorStop(.7, col+'12'); g.addColorStop(1, col+'00');
    ctx.fillStyle = g; ctx.fill(fillPath);
  }
  if(opts.glow !== false){ ctx.shadowColor = col; ctx.shadowBlur = 10; }
  ctx.strokeStyle = col; ctx.lineWidth = opts.width||2;
  ctx.lineJoin='round'; ctx.lineCap='round';
  ctx.stroke(path);
  ctx.shadowBlur = 0;
  return {X, Y};
}

/**
 * Trace une série avec dégradé sous la courbe et lueur.
 * data: tableau de nombres. opts: {color, glow, fill, min, max, width, pad}
 */
function drawLine(ctx, data, w, h, opts={}){
  if(data.length<2) return;
  const pad = opts.pad ?? 10;
  const mn = opts.min ?? Math.min(...data), mx = opts.max ?? Math.max(...data);
  const rg = (mx-mn)||1;
  const X = i => (i/(data.length-1))*w;
  const Y = v => h-pad - ((v-mn)/rg)*(h-pad*2);
  const col = opts.color || '#22E0FF';

  if(opts.fill !== false){
    const g = ctx.createLinearGradient(0,0,0,h);
    g.addColorStop(0, col+'44'); g.addColorStop(1, col+'00');
    ctx.beginPath(); ctx.moveTo(X(0), h);
    data.forEach((v,i)=>ctx.lineTo(X(i), Y(v)));
    ctx.lineTo(X(data.length-1), h); ctx.closePath();
    ctx.fillStyle = g; ctx.fill();
  }
  if(opts.glow !== false){ ctx.shadowColor = col; ctx.shadowBlur = 12; }
  ctx.beginPath();
  data.forEach((v,i)=> i? ctx.lineTo(X(i),Y(v)) : ctx.moveTo(X(i),Y(v)));
  ctx.strokeStyle = col; ctx.lineWidth = opts.width||2;
  ctx.lineJoin='round'; ctx.lineCap='round'; ctx.stroke();
  ctx.shadowBlur = 0;
  return {X, Y};
}

/** Compteur animé : interpole el.textContent vers `to`. */
const counters = new Map();
function animNum(el, to, fn){
  counters.set(el, {cur: counters.get(el)?.cur ?? to, to, fn});
}
function tickCounters(){
  counters.forEach((c,el)=>{
    if(Math.abs(c.cur-c.to) < 1e-4){ c.cur=c.to; }
    else c.cur = lerp(c.cur, c.to, .18);
    el.textContent = c.fn(c.cur);
  });
}

/* ─────────── §2 NAVIGATION ─────────── */

let screen = 6;
$$('.tab').forEach(b => b.onclick = () => {
  const i = +b.dataset.i;
  if(i===screen) return;
  screen = i;
  $$('.tab').forEach(t=>t.classList.toggle('on', +t.dataset.i===i));
  $$('.screen').forEach((s,j)=>s.classList.toggle('on', j===i));
  Sound.play('click');
  // Certains écrans doivent se (re)dessiner à l'entrée
  if(i===1) whyDraw();
  if(i===4) planRun();
});

/* ─────────── §3 SALLE DES MARCHÉS ─────────── */

/** Chaque actif a sa propre volatilité et sa propre dérive. */
const ASSETS = [
  {sym:'NOVA', nm:'Nova Dynamics', px:184.20, vol:.9,  dr:.04,  cls:'Action'},
  {sym:'HELX', nm:'Helix Bio',     px:  62.40, vol:1.5, dr:.02,  cls:'Action'},
  {sym:'ORBT', nm:'Orbital Corp',  px: 341.80, vol:.7,  dr:.05,  cls:'Action'},
  {sym:'BTC',  nm:'Bitcoin',       px:68420,   vol:3.2, dr:.03,  cls:'Crypto'},
  {sym:'ETH',  nm:'Ethereum',      px: 3180,   vol:3.6, dr:.01,  cls:'Crypto'},
  {sym:'SOL',  nm:'Solana',        px:  142.7, vol:4.8, dr:-.02, cls:'Crypto'},
  {sym:'CAC',  nm:'CAC 40',        px: 7840,   vol:.45, dr:.03,  cls:'Indice'},
  {sym:'SPX',  nm:'S&P 500',       px: 5420,   vol:.4,  dr:.04,  cls:'Indice'},
  {sym:'GOLD', nm:'Or (once)',     px: 2380,   vol:.5,  dr:.02,  cls:'Matière'},
  {sym:'OIL',  nm:'Pétrole Brent', px:   82.4, vol:1.6, dr:-.01, cls:'Matière'},
];
// État vivant de chaque actif
ASSETS.forEach(a=>{ a.open=a.px; a.hist=Array.from({length:90},(_,i)=>a.px*(1+gauss()*.002)); });

let sel = ASSETS[0];

/* -- Construction des cartes d'actifs -- */
const assetsEl = $('#assets');
ASSETS.forEach((a,i)=>{
  const d = document.createElement('div');
  d.className = 'asset' + (i===0?' sel':'');
  d.innerHTML = `<div class="sym">${a.sym}</div><div class="nm">${a.nm} · ${a.cls}</div>
    <div class="px num">—</div><div class="ch num">—</div><canvas style="height:32px"></canvas>`;
  d.onclick = () => {
    sel = a; Sound.play('click');
    $$('.asset').forEach(x=>x.classList.remove('sel'));
    d.classList.add('sel');
    const ch = (a.px/a.open-1)*100;
    toast(`${a.nm} · ${fmt(a.px, a.px>1000?0:2)} · ${ch>=0?'+':''}${fmt(ch,2)}%`);
  };
  assetsEl.appendChild(d);
  a.el = d;
  a.pxEl = d.querySelector('.px'); a.chEl = d.querySelector('.ch');
  a.spark = d.querySelector('canvas');
});

/* -- Bandeau défilant (dupliqué pour un défilement sans couture) -- */
function buildTicker(){
  const html = ASSETS.map(a=>`<span class="tk" data-s="${a.sym}"><b>${a.sym}</b>
    <span class="v">—</span><span class="c">—</span></span>`).join('');
  $('#ticker').innerHTML = html + html;
}
buildTicker();

/* -- Places financières : coordonnées sur la carte + vrais fuseaux horaires.
      `tz` est un identifiant IANA : le navigateur gère l'heure d'été tout seul.
      `open`/`close` = heures d'ouverture LOCALES de la bourse, en heures décimales. -- */
const CITIES = [
  {n:'NEW YORK',  x:.255, y:.415, tz:'America/New_York',    open:9.5,  close:16,   d:[1,2,3,4,5]},
  {n:'SÃO PAULO', x:.335, y:.720, tz:'America/Sao_Paulo',   open:10,   close:17,   d:[1,2,3,4,5]},
  {n:'LONDRES',   x:.470, y:.320, tz:'Europe/London',       open:8,    close:16.5, d:[1,2,3,4,5]},
  {n:'PARIS',     x:.490, y:.360, tz:'Europe/Paris',        open:9,    close:17.5, d:[1,2,3,4,5]},
  {n:'FRANCFORT', x:.520, y:.340, tz:'Europe/Berlin',       open:9,    close:17.5, d:[1,2,3,4,5]},
  {n:'DUBAÏ',     x:.620, y:.500, tz:'Asia/Dubai',          open:10,   close:15,   d:[1,2,3,4,0]},
  {n:'HONG KONG', x:.790, y:.480, tz:'Asia/Hong_Kong',      open:9.5,  close:16,   d:[1,2,3,4,5]},
  {n:'TOKYO',     x:.860, y:.400, tz:'Asia/Tokyo',          open:9,    close:15,   d:[1,2,3,4,5]},
  {n:'SYDNEY',    x:.880, y:.750, tz:'Australia/Sydney',    open:10,   close:16,   d:[1,2,3,4,5]},
];

/** Heure locale d'une place + si sa bourse est ouverte maintenant. */
function cityTime(c){
  const now = new Date();
  // Intl fait tout le travail : décalage ET heure d'été.
  const p = new Intl.DateTimeFormat('fr-FR',{timeZone:c.tz, hour:'2-digit',
    minute:'2-digit', weekday:'short', hour12:false}).formatToParts(now);
  const get = t => p.find(x=>x.type===t)?.value || '';
  const H = +get('hour'), M = +get('minute');
  // Jour de la semaine dans CE fuseau (peut différer du nôtre)
  const wd = new Date(now.toLocaleString('en-US',{timeZone:c.tz})).getDay();
  const dec = H + M/60;
  const open = c.d.includes(wd) && dec >= c.open && dec < c.close;
  return {h:String(H).padStart(2,'0'), m:String(M).padStart(2,'0'), open, dec, wd};
}
// Points HTML positionnés au-dessus du canvas de la carte
const wrap = $('#worldwrap');
CITIES.forEach(c=>{
  const d = document.createElement('div');
  d.className='mkt-dot';
  d.style.left = c.x*100+'%'; d.style.top = c.y*100+'%';
  d.innerHTML = `<span class="lbl">${c.n}</span>`;
  d.onclick = ()=>{
    const t = cityTime(c);
    toast(`${c.n} — ${t.h}:${t.m} local · ${t.open?'bourse ouverte':'bourse fermée'}`);
    Sound.play('click');
  };
  wrap.appendChild(d); c.el = d; c.act = Math.random();
});

// Ligne d'horloges sous la carte
$('#clocks').innerHTML = CITIES.map((c,i)=>`
  <div class="clk shut" id="clk${i}">
    <div>
      <div class="city">${c.n}</div>
      <div class="t">--:--</div>
    </div>
    <div style="display:flex;align-items:center;gap:5px">
      <span class="st">—</span><span class="dot-i"></span>
    </div>
  </div>`).join('');

/** Met à jour les horloges et l'état ouvert/fermé. Appelé ~1×/seconde. */
let lastClockMin = -1;
function updClocks(force){
  const now = new Date();
  if(!force && now.getMinutes()===lastClockMin) return;   // ne recalcule qu'au changement de minute
  lastClockMin = now.getMinutes();

  $('#utcNow').textContent = 'UTC ' +
    new Intl.DateTimeFormat('fr-FR',{timeZone:'UTC',hour:'2-digit',minute:'2-digit',
      hour12:false}).format(now);

  CITIES.forEach((c,i)=>{
    const t = cityTime(c);
    c.isOpen = t.open;
    const el = $('#clk'+i);
    el.className = 'clk ' + (t.open?'open':'shut');
    el.querySelector('.t').textContent = `${t.h}:${t.m}`;
    el.querySelector('.st').textContent = t.open ? 'OUVERT' : 'FERMÉ';
  });
}
updClocks(true);
setInterval(updClocks, 1000);

/** Dessine une carte du monde stylisée + arcs de flux entre places ouvertes. */
let mapPhase = 0;
function drawWorld(){
  const cv = $('#worldMap'); const {ctx,w,h} = fitCanvas(cv);
  mapPhase += .004;

  // Bande de nuit : le côté de la Terre qui n'est pas éclairé.
  // L'angle vient de l'heure UTC réelle — la nuit avance vraiment.
  const utcH = new Date().getUTCHours() + new Date().getUTCMinutes()/60;
  // À 12h UTC le soleil est sur le méridien 0 (x≈.5 sur notre carte).
  const sunX = ((12 - utcH)/24 + .5) % 1;
  const g = ctx.createLinearGradient(0,0,w,0);
  for(let i=0;i<=20;i++){
    const t = i/20;
    // distance angulaire au point subsolaire
    let d = Math.abs(t - sunX); if(d>.5) d = 1-d;
    const night = clamp((d-.2)/.3, 0, 1);
    g.addColorStop(t, `rgba(3,5,12,${night*.55})`);
  }

  // Continents : semis déterministe, plus dense qu'avant (la carte est plus grande)
  ctx.fillStyle='rgba(120,160,255,.13)';
  for(let i=0;i<900;i++){
    const a = Math.sin(i*12.9898)*43758.5453, b = Math.sin(i*78.233)*43758.5453;
    const x=(a-Math.floor(a)), y=(b-Math.floor(b));
    const inLand =
      (x>.15&&x<.35&&y>.20&&y<.80) || (x>.42&&x<.58&&y>.18&&y<.50) ||
      (x>.55&&x<.72&&y>.35&&y<.85) || (x>.70&&x<.92&&y>.25&&y<.60) ||
      (x>.82&&x<.95&&y>.68&&y<.85);
    if(inLand) ctx.fillRect(x*w, y*h, 1.7, 1.7);
  }
  // Voile de nuit par-dessus les continents
  ctx.fillStyle = g; ctx.fillRect(0,0,w,h);

  // Arcs de flux : uniquement entre places OUVERTES. Quand tout dort, la carte se tait.
  const live = CITIES.filter(c=>c.isOpen);
  live.forEach((c,i)=>{
    const d = live[(i+1)%live.length];
    if(d===c) return;
    const x1=c.x*w,y1=c.y*h,x2=d.x*w,y2=d.y*h;
    const mx=(x1+x2)/2, my=(y1+y2)/2 - Math.abs(x2-x1)*.28;
    ctx.beginPath(); ctx.moveTo(x1,y1); ctx.quadraticCurveTo(mx,my,x2,y2);
    ctx.strokeStyle='rgba(34,224,255,.13)'; ctx.lineWidth=1; ctx.stroke();
    // paquet lumineux qui circule sur l'arc
    const t = ((mapPhase*2 + i*.13) % 1);
    const px = (1-t)**2*x1 + 2*(1-t)*t*mx + t*t*x2;
    const py = (1-t)**2*y1 + 2*(1-t)*t*my + t*t*y2;
    ctx.beginPath(); ctx.arc(px,py,2,0,7);
    ctx.fillStyle='#22E0FF'; ctx.shadowColor='#22E0FF'; ctx.shadowBlur=9;
    ctx.fill(); ctx.shadowBlur=0;
  });
  // État des places : une bourse OUVERTE brille, une fermée s'éteint.
  CITIES.forEach((c,i)=>{
    c.act = clamp(c.act + gauss()*.02, .1, 1);
    if(c.isOpen){
      c.el.style.color = '#21E39B';
      c.el.style.background = '#21E39B';
      c.el.style.boxShadow = `0 0 ${7+c.act*11}px currentColor`;
      c.el.style.opacity = 1;
    } else {
      c.el.style.color = '#7286A8';
      c.el.style.background = '#7286A8';
      c.el.style.boxShadow = 'none';
      c.el.style.opacity = .45;
    }
  });
}

/** Un pas de marché pour tous les actifs. */
function marketStep(){
  ASSETS.forEach(a=>{
    // marche aléatoire géométrique + légère dérive
    const ret = (a.dr/2000) + gauss()*a.vol/900;
    const prev = a.px;
    a.px *= (1+ret);
    a.hist.push(a.px); if(a.hist.length>90) a.hist.shift();

    const ch = (a.px/a.open - 1)*100;
    const dec = a.px>1000 ? 0 : 2;
    a.pxEl.textContent = fmt(a.px, dec);
    a.pxEl.style.color = a.px>=prev ? 'var(--green)' : 'var(--red)';
    a.chEl.textContent = (ch>=0?'+':'') + fmt(ch,2) + '%';
    a.chEl.className = 'ch num ' + (ch>=0?'up':'down');

    // flash sur mouvement notable
    if(Math.abs(ret)>a.vol/1200){
      a.el.classList.remove('flash-up','flash-dn');
      void a.el.offsetWidth;                       // force le reflow → relance l'anim
      a.el.classList.add(ret>0?'flash-up':'flash-dn');
    }
    // mini-courbe
    const {ctx,w,h} = fitCanvas(a.spark);
    drawLine(ctx, a.hist.slice(-40), w, h,
      {color: ch>=0?'#21E39B':'#FF3B6B', width:1.4, pad:4, glow:false});
  });

  // bandeau
  $$('#ticker .tk').forEach(el=>{
    const a = ASSETS.find(x=>x.sym===el.dataset.s); if(!a) return;
    const ch = (a.px/a.open-1)*100;
    el.querySelector('.v').textContent = fmt(a.px, a.px>1000?0:2);
    const c = el.querySelector('.c');
    c.textContent = (ch>=0?'▲':'▼') + fmt(Math.abs(ch),2)+'%';
    c.className = 'c ' + (ch>=0?'up':'down');
  });
}

/* ─────────── HISTORIQUES RÉELS ───────────
   Séries embarquées dans le fichier (aucun réseau, aucune clé d'API).
   Points mensuels réels, ajustés pour passer par les VRAIS extrêmes :
   une clôture de fin de mois rate les sommets et les creux, qui tombent
   presque toujours en milieu de mois. Utiliser les clôtures brutes ferait
   afficher −20% au Covid alors que la vraie chute fut de −34%.
   L'amplitude et la durée sont donc justes ; les points intermédiaires
   sont fidèles à quelques points près.                                        */
const HIST = {
  crash08:{
    t:'S&P 500 — la crise de 2008', s:'2007-2013 · sommet oct. 2007 → creux mars 2009',
    unit:'pts', start:'oct. 2007',
    d:[1565,1481,1468,1379,1331,1323,1386,1400,1280,1267,1283,1166,969,897,903,
       825,735,677,798,873,919,987,1021,1057,1036,1095,1116,1073,1105,1169,1186,
       1089,1031,1102,1049,1141,1183,1181,1257,1286,1327,1325,1345,1321,1320,
       1292,1219,1131,1253,1247,1258,1312,1366,1408,1398,1310,1362,1379,1406,
       1441,1412,1416,1426,1498,1515,1569,1598,1631,1606,1686,1633,1682,1757,
       1806,1848]
  },
  covid:{
    t:'S&P 500 — le krach du Covid', s:'2019-2021 · sommet févr. 2020 → creux mars 2020',
    unit:'pts', start:'janv. 2019',
    d:[2704,2784,2834,2946,2752,2942,2980,2926,2977,3038,3141,3231,3226,3386,
       2237,2912,3044,3100,3271,3500,3363,3270,3622,3756,3714,3811,3973,4181,
       4204,4298,4395,4523,4307,4605,4567,4766]
  },
  dotcom:{
    t:'Nasdaq — la bulle internet', s:'1999-2004 · sommet mars 2000 → creux oct. 2002',
    unit:'pts', start:'janv. 1999',
    d:[2506,2288,2461,2543,2471,2686,2638,2739,2746,2966,3336,4069,3940,4697,
       5048,3861,3401,3966,3767,4206,3673,3370,2597,2470,2773,2152,1840,2116,
       2110,2161,2027,1805,1499,1690,1931,1950,1934,1731,1845,1688,1616,1463,
       1328,1315,1172,1114,1478,1335,1320,1338,1341,1464,1596,1622,1735,1810,
       1787,1932,1960,2003,2066,2030,1994,1920,2047,1887,1930,1896,2175,2154]
  },
  btc17:{
    t:'Bitcoin — la bulle de 2017', s:'2016-2019 · sommet déc. 2017 → creux déc. 2018',
    unit:'$', start:'janv. 2016',
    d:[369,437,416,448,531,673,624,575,609,700,745,952,970,1180,1071,1348,2286,
       2492,2876,4703,4338,6468,10233,19783,10285,10397,6938,9244,7494,6404,
       7780,7037,6626,6371,4017,3194,3437,3854,4105,5350,8555,10818,10085,9630,
       8293,9199,7546,7196]
  }
};
let curHist = 'crash08', histReveal = 0;

/** Statistiques d'un historique : sommet, creux, chute, durée de récupération. */
function histStats(d){
  let peak=d[0], peakI=0, low=Infinity, lowI=0, dd=0;
  // Le plus gros drawdown : on cherche le pire creux APRÈS un sommet.
  let runPeak=d[0], runPeakI=0;
  d.forEach((v,i)=>{
    if(v>runPeak){ runPeak=v; runPeakI=i; }
    const draw = (runPeak-v)/runPeak;
    if(draw>dd){ dd=draw; peak=runPeak; peakI=runPeakI; low=v; lowI=i; }
  });
  // Combien de mois pour retrouver le sommet ?
  let rec = -1;
  for(let i=lowI;i<d.length;i++) if(d[i]>=peak){ rec = i-peakI; break; }
  return {peak, peakI, low, lowI, dd, rec};
}

/** Graphique historique : révélation progressive, zone de chute mise en avant. */
function drawMain(){
  const cv = $('#mainChart'); const {ctx,w,h} = fitCanvas(cv);
  const H = HIST[curHist], d = H.d;
  const st = histStats(d);

  // Révélation : la courbe se trace, comme si on revivait la période.
  if(histReveal < d.length) histReveal += d.length/240;
  const n = Math.max(2, Math.min(Math.round(histReveal), d.length));
  const view = d.slice(0, n);

  const gut=52, pad=16;
  const mn=Math.min(...d)*.95, mx=Math.max(...d)*1.05, rg=mx-mn;
  const Y = v => pad + (mx-v)/rg*(h-pad*2);
  const Xp = i => gut + (i/(d.length-1))*(w-gut-10);

  // Grille + axe
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  ctx.strokeStyle='rgba(120,160,255,.06)'; ctx.lineWidth=1;
  for(let i=0;i<=4;i++){
    const v=mn+rg*i/4, y=Y(v);
    ctx.beginPath(); ctx.moveTo(gut,crisp(y)); ctx.lineTo(w-10,crisp(y)); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.7)'; ctx.textAlign='right';
    ctx.fillText(axMoney(v), gut-6, Math.round(y));
  }
  ctx.textAlign='left';

  // Zone du krach : du sommet au creux, en rouge. C'est le sujet.
  if(n > st.peakI){
    const x1=Xp(st.peakI), x2=Xp(Math.min(n-1, st.lowI));
    ctx.fillStyle='rgba(255,59,107,.08)';
    ctx.fillRect(x1, pad, x2-x1, h-pad*2);
    ctx.strokeStyle='rgba(255,59,107,.22)'; ctx.setLineDash([3,3]);
    ctx.beginPath(); ctx.moveTo(crisp(x1),pad); ctx.lineTo(crisp(x1),h-pad);
    ctx.stroke(); ctx.setLineDash([]);
  }

  // La courbe : verte tant qu'on monte vers le sommet, rouge dans la chute,
  // cyan pendant la remontée. Le coloriage raconte l'histoire tout seul.
  const seg = (a,b,col)=>{
    if(b<=a) return;
    ctx.beginPath();
    for(let i=a;i<=Math.min(b,n-1);i++){
      const x=Xp(i), y=Y(d[i]);
      i===a?ctx.moveTo(x,y):ctx.lineTo(x,y);
    }
    ctx.strokeStyle=col; ctx.lineWidth=2; ctx.lineJoin='round'; ctx.lineCap='round';
    ctx.shadowColor=col; ctx.shadowBlur=8; ctx.stroke(); ctx.shadowBlur=0;
  };
  seg(0, st.peakI, '#21E39B');
  seg(st.peakI, st.lowI, '#FF3B6B');
  seg(st.lowI, d.length-1, '#22E0FF');

  // Repères sommet / creux
  if(n>st.peakI){
    const x=Xp(st.peakI), y=Y(st.peak);
    ctx.beginPath(); ctx.arc(x,y,3.5,0,7); ctx.fillStyle='#21E39B'; ctx.fill();
    ctx.fillStyle='rgba(33,227,155,.9)'; ctx.font='700 9px ui-monospace,monospace';
    ctx.fillText('sommet', x+6, y-6);
  }
  if(n>st.lowI){
    const x=Xp(st.lowI), y=Y(st.low);
    ctx.beginPath(); ctx.arc(x,y,3.5,0,7); ctx.fillStyle='#FF3B6B'; ctx.fill();
    ctx.fillStyle='rgba(255,59,107,.9)'; ctx.font='700 9px ui-monospace,monospace';
    ctx.fillText('creux', x+6, y+12);
  }

  // Étiquette de début de série
  ctx.fillStyle='rgba(114,134,168,.55)'; ctx.font='8px ui-monospace,monospace';
  ctx.fillText(H.start, gut+2, h-4);

  // KPI (une seule écriture quand la révélation est finie)
  $('#hPeak').textContent = axMoney(st.peak)+' '+H.unit;
  $('#hLow').textContent = axMoney(st.low)+' '+H.unit;
  $('#hDD').textContent = '−'+(st.dd*100).toFixed(0)+'%';
  $('#hRec').textContent = st.rec>0 ? `${st.rec} mois` : 'pas encore';
  $('#hRec').style.color = st.rec>36 ? 'var(--red)' : st.rec>0 ? 'var(--amber)' : 'var(--ink-dim)';
}

/* Sélecteur d'historique */
$$('#hPick button').forEach(b=>b.onclick=()=>{
  curHist = b.dataset.h; histReveal = 0;
  $$('#hPick button').forEach(x=>x.classList.toggle('on',x===b));
  $('#hTitle').textContent = HIST[curHist].t;
  $('#hSub').textContent = HIST[curHist].s;
  Sound.play('click');
});
$('#hTitle').textContent = HIST.crash08.t;
$('#hSub').textContent = HIST.crash08.s;

/* ─────────── §4 POURQUOI UN PRIX MONTE ─────────── */

/**
 * Modèle simple mais honnête :
 *  - bénéfices / innovation / concurrence → la VALEUR de l'entreprise
 *  - taux d'intérêt → à quel multiple on paie cette valeur
 *  - peur / euphorie → écart du PRIX autour de la valeur
 * Le joueur voit deux courbes : la valeur (lente) et le prix (nerveux).
 */
const FORCES = [
  {id:'ben',  n:'Bénéfices',        v:50, d:"L'argent que gagne l'entreprise", c:'#21E39B'},
  {id:'inno', n:'Innovation',       v:50, d:"Ses chances de gagner demain",     c:'#22E0FF'},
  {id:'conc', n:'Concurrence',      v:50, d:"Les autres qui veulent sa place",  c:'#FFB03A'},
  {id:'taux', n:"Taux d'intérêt",   v:50, d:"Le prix de l'argent",              c:'#A97BFF'},
  {id:'peur', n:'Peur',             v:20, d:"Tout le monde veut sortir",        c:'#FF3B6B'},
  {id:'euph', n:'Euphorie',         v:20, d:"Tout le monde veut entrer",        c:'#FF7AC8'},
];

$('#forces').innerHTML = '<h3>Les six forces</h3>' + FORCES.map(f=>`
  <div class="slider-row">
    <label>${f.n} <b id="v_${f.id}">${f.v}</b></label>
    <input type="range" id="f_${f.id}" min="0" max="100" value="${f.v}">
    <div style="font-size:10px;color:var(--ink-dim);margin-top:5px">${f.d}</div>
    <div class="force-bar"><i id="b_${f.id}" style="background:${f.c}"></i></div>
  </div>`).join('');

let whyFair=[100], whyPx=[100], whyT=0;
FORCES.forEach(f=>{
  const s = $('#f_'+f.id);
  s.oninput = () => {
    f.v = +s.value;
    $('#v_'+f.id).textContent = f.v;
    $('#b_'+f.id).style.width = f.v+'%';
    Sound.play('tick');
  };
  $('#b_'+f.id).style.width = f.v+'%';
});

/** Un pas du laboratoire : recalcule valeur cible et prix. */
function whyStep(){
  const F = Object.fromEntries(FORCES.map(f=>[f.id, f.v/50 - 1]));   // −1 … +1
  whyT++;

  // Valeur intrinsèque : bénéfices et innovation la poussent, concurrence la ronge,
  // les taux élevés font baisser le multiple qu'on accepte de payer.
  const target = 100 * (1 + F.ben*.55 + F.inno*.35 - F.conc*.30 - F.taux*.40);
  const last = whyFair[whyFair.length-1];
  whyFair.push(lerp(last, target, .05));                              // la valeur bouge lentement

  // Le prix : il tourne autour de la valeur, poussé par les émotions.
  const emo   = (FORCES[5].v - FORCES[4].v)/100;                      // euphorie − peur
  const noise = FORCES[4].v/100 * 2.2 + FORCES[5].v/100 * 1.4 + .3;   // les émotions font trembler
  const p = whyPx[whyPx.length-1];
  const pull = (whyFair[whyFair.length-1]*(1+emo*.45) - p) * .04;     // rappel vers la valeur
  whyPx.push(Math.max(1, p + pull + gauss()*noise*.6));

  if(whyFair.length>240){ whyFair.shift(); whyPx.shift(); }
}

function whyDraw(){
  const cv = $('#whyChart'); const {ctx,w,h} = fitCanvas(cv);
  const all = whyFair.concat(whyPx);
  const mn = Math.min(...all)*.97, mx = Math.max(...all)*1.03, pad=22;
  grid(ctx,w,h,pad);
  // valeur : ligne calme en pointillés
  ctx.setLineDash([5,5]);
  drawLine(ctx, whyFair, w, h, {color:'#22E0FF', min:mn, max:mx, fill:false, width:1.6, pad});
  ctx.setLineDash([]);
  // prix : ligne nerveuse
  const px = whyPx[whyPx.length-1], fair = whyFair[whyFair.length-1];
  const gap = (px/fair-1)*100;
  drawLine(ctx, whyPx, w, h,
    {color: gap>8?'#FF7AC8': gap<-8?'#FF3B6B':'#E8EFFF', min:mn, max:mx, pad});

  // légende
  ctx.font='600 10px ui-monospace,monospace';
  ctx.fillStyle='#22E0FF'; ctx.fillText('— — valeur', 12, 18);
  ctx.fillStyle='#E8EFFF'; ctx.fillText('——— prix payé', 12, 32);

  animNum($('#wFair'), fair, v=>fmt(v,1));
  animNum($('#wPx'), px, v=>fmt(v,1));
  const g = $('#wGap');
  animNum(g, gap, v=>(v>=0?'+':'')+fmt(v,1)+'%');
  g.style.color = Math.abs(gap)>15 ? '#FF3B6B' : Math.abs(gap)>7 ? '#FFB03A' : '#21E39B';
  $('#wGapH').textContent =
    gap >  15 ? 'bulle : on paie le rêve' :
    gap >   7 ? 'le marché s\'emballe' :
    gap <  -15? 'panique : soldes' :
    gap <   -7? 'le marché doute' : 'prix ≈ valeur';
}

/* ─────────── §5 LES PIÈGES ─────────── */

/**
 * Quatre méthodes. Chacune a une espérance réelle par trade.
 * win = taux de réussite, avgW/avgL = gain/perte moyens (en R),
 * size = fraction du capital risquée, fee = frais par trade (en R).
 */
const STRATS = [
  {id:'infl', t:"Je suis un influenceur",
   d:"Je suis les signaux du gars aux montres. 8 trades par jour.",
   q:'« 92% de réussite garanti »',
   win:.68, avgW:.55, avgL:1.6, size:.06, fee:.04, col:'#FF3B6B'},

  {id:'allin', t:"Je mise gros",
   d:"Quand j'ai une conviction, j'y vais à fond.",
   q:'« La fortune sourit aux audacieux »',
   win:.52, avgW:1.5, avgL:1.5, size:.30, fee:.01, col:'#FFB03A'},

  {id:'martin', t:"Je double après chaque perte",
   d:"Mathématiquement je finis toujours par gagner.",
   q:'« Impossible de perdre 10 fois de suite »',
   win:.55, avgW:1, avgL:1, size:.02, fee:.01, col:'#A97BFF', martingale:true},

  {id:'edge', t:"Petit avantage, répété",
   d:"Je perds souvent. Mes gains sont plus gros que mes pertes.",
   q:'« Ennuyeux. Et alors ? »',
   win:.42, avgW:2.1, avgL:1, size:.015, fee:.02, col:'#21E39B'},
];

$('#strats').innerHTML = STRATS.map((s,i)=>`
  <button class="strat${i===0?' sel':''}" data-i="${i}">
    <div class="t">${s.t}</div><div class="d">${s.d}</div><div class="q">${s.q}</div>
  </button>`).join('');

let curStrat = 0, simCurves = [], simAnim = 0, simTarget = 0;
$$('.strat').forEach(b=>b.onclick=()=>{
  curStrat = +b.dataset.i; Sound.play('click');
  $$('.strat').forEach(x=>x.classList.remove('sel')); b.classList.add('sel');
});

/**
 * Joue N trades d'une stratégie. Retourne la courbe de capital + les stats.
 * Le capital ne peut pas descendre sous 0 : la ruine est absorbante.
 */
function runStrat(s, n=400, start=10000){
  let cap = start, peak = start, dd = 0, w = 0, gross = 0, loss = 0, streak = 0, ruined = -1;
  const curve = [cap];
  for(let i=0;i<n;i++){
    if(cap <= start*.02){ ruined = ruined<0 ? i : ruined; curve.push(0); continue; }
    // taille de position (la martingale double après chaque perte)
    let sz = s.size * (s.martingale ? Math.min(2**streak, 64) : 1);
    sz = Math.min(sz, 1);
    const risk = cap * sz;
    const win = Math.random() < s.win;
    let pnl = win ? risk*s.avgW : -risk*s.avgL;
    pnl -= risk * s.fee;                       // frais/slippage : le tueur silencieux
    cap = Math.max(0, cap + pnl);
    streak = win ? 0 : streak+1;
    if(win){ w++; gross += pnl; } else loss += -pnl;
    peak = Math.max(peak, cap);
    dd = Math.max(dd, (peak-cap)/peak);
    curve.push(cap);
  }
  return {
    curve, final:cap,
    winRate: w/n,
    pf: loss>0 ? gross/loss : 99,
    exp: (cap/start-1)/n,
    dd, ruined
  };
}

/** Affiche les KPI d'une exécution. */
function showSimKpi(r, s){
  const ruined = r.ruined >= 0;
  $('#simKpi').innerHTML = [
    ['Capital final', ruined ? 'RUINÉ' : money(r.final),
      ruined ? `mort au trade ${r.ruined}` : 'départ : 10 000 €',
      ruined ? 'var(--red)' : r.final>10000?'var(--green)':'var(--amber)'],
    ['Taux de réussite', (r.winRate*100).toFixed(0)+'%', 'trades gagnants', 'var(--ink)'],
    ['Profit factor', r.pf.toFixed(2), r.pf>1?'gains > pertes':'pertes > gains',
      r.pf>1.2?'var(--green)':r.pf>1?'var(--amber)':'var(--red)'],
    ['Pire chute', '−'+(r.dd*100).toFixed(0)+'%', 'depuis le sommet',
      r.dd>.5?'var(--red)':r.dd>.25?'var(--amber)':'var(--green)'],
  ].map(([k,v,h,c])=>`<div class="kpi"><div class="k">${k}</div>
    <div class="v" style="color:${c}">${v}</div><div class="h">${h}</div></div>`).join('');

  const V = $('#simVerdict'); V.style.display='block';
  const good = r.final > 10000 && r.dd < .35;
  V.style.background = good ? 'rgba(33,227,155,.08)' : 'rgba(255,59,107,.08)';
  V.style.border = '1px solid ' + (good ? 'rgba(33,227,155,.3)' : 'rgba(255,59,107,.3)');
  V.style.color = good ? 'var(--green)' : 'var(--red)';
  V.textContent = {
    infl:  `${(r.winRate*100).toFixed(0)}% de trades gagnants. Et le compte est vide. Gagner souvent ne veut rien dire si tu perds gros les fois où tu perds.`,
    allin: `Une seule série noire suffit. Miser 30% par trade, c'est jouer sa vie sur un tirage.`,
    martin:`Ça marche. Ça marche. Ça marche. Puis 8 pertes d'affilée, et 256× la mise de départ. Il n'y a pas assez d'argent sur Terre.`,
    edge:  `42% de réussite. Tu perds plus souvent que tu ne gagnes. C'est la seule qui tienne debout.`
  }[s.id];
}

$('#runSim').onclick = () => {
  const s = STRATS[curStrat];
  const r = runStrat(s, 400);
  simCurves = [{curve:r.curve, col:s.col, label:s.t}];
  simAnim = 0; simTarget = r.curve.length;
  showSimKpi(r, s);
  $('#simStatus').textContent = 'Exécution en cours…';
  Sound.play(r.final>10000?'win':'lose');
};

$('#runAll').onclick = () => {
  simCurves = STRATS.map(s=>({curve:runStrat(s,400).curve, col:s.col, label:s.t}));
  simAnim = 0; simTarget = 401;
  $('#simVerdict').style.display='none';
  $('#simKpi').innerHTML = STRATS.map((s,i)=>{
    const f = simCurves[i].curve[400];
    return `<div class="kpi"><div class="k" style="color:${s.col}">${s.t}</div>
      <div class="v" style="font-size:17px;color:${f>10000?'var(--green)':'var(--red)'}">
      ${f<200?'RUINÉ':money(f)}</div></div>`;
  }).join('');
  $('#simStatus').textContent = 'Les 4 méthodes, mêmes conditions.';
  Sound.play('click');
};

/** Formate un capital de façon compacte pour un axe : 10k, 1.2M… */
function axMoney(v){
  if(v>=1e6) return (v/1e6).toFixed(v>=1e7?0:1)+'M';
  if(v>=1e3) return Math.round(v/1e3)+'k';
  return Math.round(v)+'';
}

function drawSim(){
  const cv = $('#simChart'); const {ctx,w,h} = fitCanvas(cv);
  const pad = 20, gut = 44;
  if(!simCurves.length){
    grid(ctx,w,h,pad);
    ctx.fillStyle='rgba(114,134,168,.5)'; ctx.font='12px system-ui'; ctx.textAlign='center';
    ctx.fillText('Choisis une méthode, puis lance les 400 trades.', w/2, h/2);
    ctx.textAlign='left'; return;
  }
  // Révélation plus lente : on VOIT la courbe se construire trade après trade.
  if(simAnim < simTarget) simAnim += Math.max(.4, simTarget/700);
  const n = Math.max(2, Math.min(Math.floor(simAnim), simTarget));

  // Échelle log : indispensable quand une courbe explose et l'autre meurt.
  const all = simCurves.flatMap(c=>c.curve.slice(0,n));
  const mx = Math.max(11000, ...all);
  const L = v => Math.log10(Math.max(v, 100));
  const mnL = L(100), mxL = L(mx*1.15);

  // Axe vertical chiffré en décades réelles (100, 1k, 10k, 100k…)
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  for(let e=2; e<=Math.ceil(mxL); e++){
    const y = h-pad - ((e-mnL)/(mxL-mnL))*(h-pad*2);
    if(y < pad-2 || y > h-pad+2) continue;
    ctx.beginPath(); ctx.moveTo(gut,crisp(y)); ctx.lineTo(w,crisp(y)); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.75)'; ctx.textAlign='right';
    ctx.fillText(axMoney(10**e)+' €', gut-6, Math.round(y));
  }
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';

  // Ligne du capital de départ
  const y0 = h-pad - ((L(10000)-mnL)/(mxL-mnL))*(h-pad*2);
  ctx.setLineDash([4,4]); ctx.strokeStyle='rgba(232,239,255,.30)';
  ctx.beginPath(); ctx.moveTo(gut,y0); ctx.lineTo(w,y0); ctx.stroke(); ctx.setLineDash([]);

  // Zone de ruine : sous ce seuil, le compte est mort. On la MONTRE.
  const yR = h-pad - ((L(200)-mnL)/(mxL-mnL))*(h-pad*2);
  ctx.fillStyle='rgba(255,59,107,.07)';
  ctx.fillRect(gut, yR, w-gut, h-pad-yR);
  ctx.fillStyle='rgba(255,59,107,.5)'; ctx.font='9px ui-monospace,monospace';
  ctx.fillText('zone de ruine', gut+6, Math.min(h-pad-4, yR+12));

  simCurves.forEach(c=>{
    const d = c.curve.slice(0, n).map(L);
    drawSmooth(ctx, d, w, h, {color:c.col, min:mnL, max:mxL, pad, gutter:gut,
      fill:simCurves.length===1, width:2, tension:.35});
  });

  // Légende quand on compare les 4
  if(simCurves.length>1){
    ctx.font='600 9px ui-monospace,monospace'; ctx.textBaseline='middle';
    simCurves.forEach((c,i)=>{
      const y = pad+8+i*13;
      ctx.fillStyle=c.col; ctx.fillRect(gut+8, y-3, 14, 2);
      ctx.fillText(c.label, gut+27, y);
    });
    ctx.textBaseline='alphabetic';
  }
  // Axe horizontal : nombre de trades
  ctx.fillStyle='rgba(114,134,168,.6)'; ctx.font='9px ui-monospace,monospace';
  ctx.textAlign='right'; ctx.fillText(n+' trades', w-6, h-6); ctx.textAlign='left';

  if(n >= simTarget) $('#simStatus').textContent = '400 trades joués.';
}

/* ─────────── §6 LE VRAI TRADING ─────────── */

/**
 * Moteur de CHANDELIERS (OHLC) façon terminal pro.
 * Chaque bougie s'ouvre, vit N ticks (on voit son corps grandir et ses mèches
 * pousser en direct), puis se ferme et une nouvelle s'ouvre à son cours.
 * C'est la différence entre un graphique de démo et un vrai graphique.
 */
const T = {
  px:100,
  candles:[],           // {o,h,l,c,v}
  live:null,            // bougie en cours de formation
  ticksInCandle:0,
  TICKS_PER_CANDLE:6,   // 6 ticks à 5 Hz ralenti = une bougie toutes ~4 s
  MAX:70,               // bougies visibles
  pos:0, entry:0, size:0,
  cap:10000, eq:[10000], peak:10000,
  trades:[], risk:2, playing:true, tick:0,
  ema:[]                // moyenne mobile exponentielle (période 9)
};

/** Amorce l'historique pour que l'écran ne soit jamais vide. */
(function seedCandles(){
  let p = 100;
  for(let i=0;i<T.MAX;i++){
    const o = p;
    let h=o, l=o, c=o;
    for(let k=0;k<T.TICKS_PER_CANDLE;k++){
      c *= (1 + gauss()*.0026);
      h = Math.max(h,c); l = Math.min(l,c);
    }
    T.candles.push({o,h,l,c,v:Math.abs(gauss())*50+20});
    p = c;
  }
  T.px = p;
})();

/** EMA sur les clôtures. Recalculée à chaque nouvelle bougie. */
function computeEMA(period=9){
  const k = 2/(period+1);
  T.ema = [];
  let prev = T.candles[0].c;
  T.candles.forEach((cd,i)=>{
    prev = i ? cd.c*k + prev*(1-k) : cd.c;
    T.ema.push(prev);
  });
}
computeEMA();

$('#risk').oninput = e => {
  T.risk = +e.target.value;
  $('#riskV').textContent = T.risk + '%';
  const n = $('#riskNote');
  // Combien de pertes consécutives avant de perdre la moitié du capital ?
  const toHalf = Math.ceil(Math.log(.5)/Math.log(1 - T.risk/100));
  n.textContent = `${toHalf} pertes d'affilée et il te reste la moitié du compte.`;
  n.style.color = T.risk>10 ? 'var(--red)' : T.risk>5 ? 'var(--amber)' : 'var(--ink-dim)';
  Sound.play('tick');
};
$('#risk').dispatchEvent(new Event('input'));

$('#tPlay').onclick = e => {
  T.playing = !T.playing;
  e.currentTarget.textContent = T.playing ? '⏸ Pause' : '▶ Reprendre';
  Sound.play('click');
};
$('#tReset').onclick = () => {
  // Reconstruit un historique de bougies propre
  T.candles = []; T.live = null; T.px = 100;
  let p = 100;
  for(let i=0;i<T.MAX;i++){
    const o = p; let hh=o, ll=o, c=o;
    for(let k=0;k<T.TICKS_PER_CANDLE;k++){
      c *= (1 + gauss()*.0026);
      hh = Math.max(hh,c); ll = Math.min(ll,c);
    }
    T.candles.push({o,h:hh,l:ll,c,v:Math.abs(gauss())*50+20});
    p = c;
  }
  T.px = p;
  computeEMA();
  Object.assign(T, {pos:0, cap:10000, eq:[10000], peak:10000, trades:[]});
  updTradeUI(); Sound.play('click'); toast('Compte réinitialisé.');
};

/** Ouvre une position. dir : +1 achat, −1 vente à découvert. */
function openPos(dir){
  if(T.pos) return;
  T.pos = dir; T.entry = T.px; T.size = T.cap * T.risk/100;
  updTradeUI(); Sound.play(dir>0?'up':'down');
}
/** Clôture la position et enregistre le résultat. */
function closePos(){
  if(!T.pos) return;
  const pnl = T.size * ((T.px/T.entry - 1) * T.pos) * 12;  // levier implicite ×12
  T.cap = Math.max(0, T.cap + pnl);
  T.trades.push(pnl);
  T.eq.push(T.cap); if(T.eq.length>400) T.eq.shift();
  T.peak = Math.max(T.peak, T.cap);
  T.pos = 0;
  Sound.play(pnl>0?'win':'lose');
  toast((pnl>0?'+':'') + money(pnl));
  updTradeUI();
}
$('#bLong').onclick  = ()=>openPos(1);
$('#bShort').onclick = ()=>openPos(-1);
$('#bClose').onclick = closePos;

/** Statistiques du compte + boutons. */
function updTradeUI(){
  const b = $('#tPos');
  b.className = 'pos-badge ' + (T.pos>0?'long':T.pos<0?'short':'flat');
  b.innerHTML = '<i class="blip"></i>' + (T.pos>0?'ACHETÉ':T.pos<0?'VENDU':'NEUTRE');
  $('#bLong').disabled = $('#bShort').disabled = !!T.pos;
  $('#bClose').disabled = !T.pos;
  $('#tCount').textContent = T.trades.length + ' trade' + (T.trades.length>1?'s':'');

  const wins = T.trades.filter(p=>p>0), losses = T.trades.filter(p=>p<=0);
  const gross = wins.reduce((a,b)=>a+b,0), gloss = -losses.reduce((a,b)=>a+b,0);
  const pf = gloss>0 ? gross/gloss : (gross>0?99:0);
  const wr = T.trades.length ? wins.length/T.trades.length : 0;
  const exp = T.trades.length ? T.trades.reduce((a,b)=>a+b,0)/T.trades.length : 0;
  const dd = (T.peak - T.cap)/T.peak;

  $('#tKpi').innerHTML = [
    ['Capital', money(T.cap), T.cap>=10000?'var(--green)':'var(--red)'],
    ['Chute max', '−'+(dd*100).toFixed(1)+'%', dd>.2?'var(--red)':'var(--ink)'],
    ['Profit factor', pf?pf.toFixed(2):'—', pf>1?'var(--green)':'var(--red)'],
    ['Réussite', (wr*100).toFixed(0)+'%', 'var(--ink)'],
    ['Espérance', (exp>=0?'+':'')+fmt(exp,0)+' €', exp>0?'var(--green)':'var(--red)'],
    ['Trades', T.trades.length, 'var(--ink)'],
  ].map(([k,v,c])=>`<div class="kpi"><div class="k">${k}</div>
    <div class="v" style="font-size:17px;color:${c}">${v}</div></div>`).join('');
}
updTradeUI();

function tradeStep(){
  if(!T.playing) return;
  T.tick++;
  // Régimes de marché : tendance lente qui s'inverse, plus du bruit.
  const regime = Math.sin(T.tick/300)*.018;
  T.px *= (1 + regime/100 + gauss()*.0026);

  // Ouvre une bougie si besoin
  if(!T.live){
    T.live = {o:T.px, h:T.px, l:T.px, c:T.px, v:0};
    T.ticksInCandle = 0;
  }
  // Fait vivre la bougie en cours : mèches et corps évoluent sous les yeux
  T.live.c = T.px;
  T.live.h = Math.max(T.live.h, T.px);
  T.live.l = Math.min(T.live.l, T.px);
  T.live.v += Math.abs(gauss())*9 + 3;
  T.ticksInCandle++;

  // Clôture
  if(T.ticksInCandle >= T.TICKS_PER_CANDLE){
    T.candles.push(T.live);
    if(T.candles.length > T.MAX) T.candles.shift();
    T.live = null;
    computeEMA();
    Sound.play('tick');
  }
}

function drawTrade(){
  const cv = $('#tradeChart'); const {ctx,w,h} = fitCanvas(cv);

  // Découpage vertical : prix en haut, volumes en bas — comme un vrai terminal.
  const gut = 54, pad = 14;
  const volH = Math.max(30, h*.16);
  const priceH = h - volH - 8;

  const list = T.live ? T.candles.concat([T.live]) : T.candles;
  if(!list.length) return;

  // Échelle : bornée par les mèches, pas par les clôtures.
  let mn = Math.min(...list.map(c=>c.l)), mx = Math.max(...list.map(c=>c.h));
  if(T.pos){ mn = Math.min(mn, T.entry); mx = Math.max(mx, T.entry); }
  const m = (mx-mn)*.08 || 1; mn -= m; mx += m;
  const rg = mx-mn;
  const Y = v => pad + (mx-clamp(v,mn,mx))/rg*(priceH-pad*2);
  const iw = w - gut - 8;
  const cw = iw/list.length;              // largeur d'un pas
  const bw = Math.max(1.5, cw*.62);       // largeur du corps

  // --- Grille + axe des prix ---
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  for(let i=0;i<=4;i++){
    const v = mn + rg*i/4, y = crisp(Y(v));
    ctx.beginPath(); ctx.moveTo(gut,y); ctx.lineTo(w-8,y); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.75)'; ctx.textAlign='right';
    ctx.fillText(fmt(v,2), gut-6, Math.round(Y(v)));
  }
  ctx.textAlign='left';

  // --- Volumes ---
  const mxV = Math.max(...list.map(c=>c.v));
  list.forEach((c,i)=>{
    const x = gut + i*cw + (cw-bw)/2;
    const vh = (c.v/mxV)*(volH-6);
    ctx.fillStyle = c.c>=c.o ? 'rgba(33,227,155,.30)' : 'rgba(255,59,107,.30)';
    ctx.fillRect(x, h-vh, bw, vh);
  });

  // --- EMA 9 : ligne de tendance sous les bougies ---
  if(T.ema.length>1){
    ctx.beginPath();
    T.ema.forEach((v,i)=>{
      const x = gut + i*cw + cw/2, y = Y(v);
      i? ctx.lineTo(x,y) : ctx.moveTo(x,y);
    });
    ctx.strokeStyle='rgba(255,176,58,.75)'; ctx.lineWidth=1.4;
    ctx.stroke();
  }

  // --- Chandeliers ---
  list.forEach((c,i)=>{
    const x = gut + i*cw + cw/2;
    const up = c.c >= c.o;
    const col = up ? '#21E39B' : '#FF3B6B';
    const isLive = (i === list.length-1) && T.live;

    // Mèche alignée sur la grille de pixels
    const lw = Math.max(1, Math.round(bw*.14));
    ctx.strokeStyle = col; ctx.lineWidth = lw;
    const xw = crisp(x, lw);
    ctx.beginPath(); ctx.moveTo(xw, Math.round(Y(c.h)));
    ctx.lineTo(xw, Math.round(Y(c.l))); ctx.stroke();

    // Corps : contour si haussier, plein si baissier (convention terminal)
    const yo = Y(c.o), yc = Y(c.c);
    const top = Math.round(Math.min(yo,yc));
    const bh = Math.max(1, Math.round(Math.abs(yc-yo)));
    const bx = Math.round(x-bw/2), bwi = Math.max(1, Math.round(bw));
    if(isLive){ ctx.shadowColor = col; ctx.shadowBlur = 10; }
    if(up){
      ctx.fillStyle = 'rgba(33,227,155,.22)';
      ctx.fillRect(bx, top, bwi, bh);
      ctx.strokeStyle = col; ctx.lineWidth = 1;
      ctx.strokeRect(crisp(bx,1), crisp(top,1), bwi, bh);
    } else {
      ctx.fillStyle = col;
      ctx.fillRect(bx, top, bwi, bh);
    }
    ctx.shadowBlur = 0;
  });

  // --- Position ouverte : ligne d'entrée + zone P&L ---
  if(T.pos){
    const ye = Y(T.entry), yn = Y(T.px);
    const win = (T.px-T.entry)*T.pos > 0;
    ctx.fillStyle = win ? 'rgba(33,227,155,.09)' : 'rgba(255,59,107,.09)';
    ctx.fillRect(gut, Math.min(ye,yn), w-gut-8, Math.abs(yn-ye));
    ctx.setLineDash([5,4]);
    ctx.strokeStyle = T.pos>0?'#21E39B':'#FF3B6B'; ctx.lineWidth=1;
    ctx.beginPath(); ctx.moveTo(gut,ye); ctx.lineTo(w-8,ye); ctx.stroke();
    ctx.setLineDash([]);
    // étiquette d'entrée dans la gouttière
    ctx.fillStyle = T.pos>0?'#21E39B':'#FF3B6B';
    ctx.fillRect(0, Math.round(ye)-7, gut-2, 14);
    ctx.fillStyle='#05070E'; ctx.font='600 9px ui-monospace,monospace';
    ctx.textAlign='right'; ctx.textBaseline='middle';
    ctx.fillText(fmt(T.entry,2), gut-5, ye);
    ctx.textAlign='left';
  }

  // --- Étiquette du prix courant : le repère le plus lu d'un terminal ---
  const yp = Y(T.px);
  const upNow = T.live ? T.px>=T.live.o : true;
  const pc = upNow ? '#21E39B' : '#FF3B6B';
  ctx.setLineDash([2,3]); ctx.strokeStyle = pc; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(gut,yp); ctx.lineTo(w-8,yp); ctx.stroke(); ctx.setLineDash([]);
  ctx.fillStyle = pc;
  ctx.fillRect(0, Math.round(yp)-8, gut-2, 16);
  ctx.fillStyle='#05070E'; ctx.font='700 10px ui-monospace,monospace';
  ctx.textAlign='right'; ctx.textBaseline='middle';
  ctx.fillText(fmt(T.px,2), gut-5, yp);
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';

  // Séparateur prix / volumes
  ctx.strokeStyle='rgba(120,160,255,.12)';
  ctx.beginPath(); ctx.moveTo(gut, priceH+4); ctx.lineTo(w-8, priceH+4); ctx.stroke();
  ctx.fillStyle='rgba(114,134,168,.55)'; ctx.font='8px ui-monospace,monospace';
  ctx.fillText('VOLUME', gut+4, priceH+14);
  ctx.fillStyle='rgba(255,176,58,.75)';
  ctx.fillText('EMA 9', gut+4, 12);

  // --- Bandeau haut ---
  $('#tPx').textContent = fmt(T.px,2);
  const p = $('#tPnl');
  if(T.pos){
    const pnl = T.size * ((T.px/T.entry-1)*T.pos) * 12;
    p.textContent = (pnl>=0?'+':'') + money(pnl) + ' en cours';
    p.className = 'num ' + (pnl>=0?'up':'down');
  } else p.textContent = '';

  // --- Courbe de capital ---
  const c2 = $('#eqChart'); const g = fitCanvas(c2);
  const eq = T.eq.length>1 ? T.eq : [10000,10000];
  drawSmooth(g.ctx, eq, g.w, g.h,
    {color: T.cap>=10000?'#21E39B':'#FF3B6B', pad:12, width:1.8, tension:.3});
}

/* ─────────── §8 CONSTRUIS TON PLAN ─────────── */

const PLAN = [
  {id:'risk',  n:'Risque par trade',    min:.5, max:20, step:.5, v:2,  u:'%'},
  {id:'win',   n:'Taux de réussite',    min:25, max:70, step:1,  v:45, u:'%'},
  {id:'rr',    n:'Gain / perte',        min:.5, max:4,  step:.1, v:1.8,u:'×'},
  {id:'fee',   n:'Frais par trade',     min:0,  max:.5, step:.02,v:.06,u:'R'},
  {id:'n',     n:'Nombre de trades',    min:50, max:1000,step:50, v:300,u:''},
];
$('#planCtl').innerHTML = '<h3>Tes règles</h3>' + PLAN.map(p=>`
  <div class="slider-row">
    <label>${p.n} <b id="pv_${p.id}">${p.v}${p.u}</b></label>
    <input type="range" id="pp_${p.id}" min="${p.min}" max="${p.max}" step="${p.step}" value="${p.v}">
  </div>`).join('') +
  `<div style="font-size:11px;color:var(--ink-dim);line-height:1.6;margin-top:8px;
    padding-top:12px;border-top:1px solid var(--line)">
    Chaque changement relance 1 000 vies parallèles. Les traits pâles sont d'autres versions de toi.
  </div>`;

let planCurves = [], planStats = {};
PLAN.forEach(p=>{
  const s = $('#pp_'+p.id);
  s.oninput = ()=>{
    p.v = +s.value; $('#pv_'+p.id).textContent = p.v + p.u;
    planRun(); Sound.play('tick');
  };
});

/** Lance 1 000 simulations avec les réglages courants. */
function planRun(){
  const g = Object.fromEntries(PLAN.map(p=>[p.id,p.v]));
  const N = Math.round(g.n), RUNS = 1000, START = 10000;
  const finals = [], samples = [];
  let ruins = 0, ddSum = 0;

  for(let r=0; r<RUNS; r++){
    let cap = START, peak = START, dd = 0;
    const keep = r < 40;                       // on ne garde que 40 courbes pour le dessin
    const cur = keep ? [cap] : null;
    for(let i=0;i<N;i++){
      if(cap <= START*.02){ cap = 0; if(keep) cur.push(0); continue; }
      const risk = cap * g.risk/100;
      const win = Math.random()*100 < g.win;
      cap += (win ? risk*g.rr : -risk) - risk*g.fee;
      cap = Math.max(0, cap);
      peak = Math.max(peak, cap);
      dd = Math.max(dd, (peak-cap)/peak);
      if(keep && i%Math.ceil(N/120)===0) cur.push(cap);
    }
    if(cap <= START*.02) ruins++;
    ddSum += dd;
    finals.push(cap);
    if(keep) samples.push(cur);
  }
  finals.sort((a,b)=>a-b);
  planCurves = samples;
  planStats = {
    median: finals[RUNS>>1],
    p10: finals[Math.floor(RUNS*.1)],
    p90: finals[Math.floor(RUNS*.9)],
    ruin: ruins/RUNS,
    dd: ddSum/RUNS,
    // Espérance par trade en R : ce chiffre décide de tout.
    edge: (g.win/100)*g.rr - (1-g.win/100) - g.fee
  };
  planDraw();
}

function planDraw(){
  const s = planStats;
  $('#planOut').innerHTML = [
    ['Espérance / trade', (s.edge>=0?'+':'')+s.edge.toFixed(3)+' R', s.edge>0?'var(--green)':'var(--red)'],
    ['Résultat médian', money(s.median), s.median>10000?'var(--green)':'var(--red)'],
    ['Mauvais scénario', money(s.p10), 'var(--red)'],
    ['Bon scénario', money(s.p90), 'var(--green)'],
    ['Chute moyenne', '−'+(s.dd*100).toFixed(0)+'%', s.dd>.4?'var(--red)':'var(--amber)'],
    ['Risque de ruine', (s.ruin*100).toFixed(1)+'%', s.ruin>.05?'var(--red)':'var(--green)'],
  ].map(([k,v,c])=>`<div class="row"><span style="color:var(--ink-dim)">${k}</span>
    <b style="color:${c}">${v}</b></div>`).join('');

  const V = $('#planVerdict');
  let msg, ok;
  if(s.edge <= 0){
    ok=false; msg = "Espérance négative. Aucun réglage de risque ne sauvera ça. Le nombre de trades ne fait qu'accélérer la fin.";
  } else if(s.ruin > .05){
    ok=false; msg = `Tu as un avantage réel — mais tu meurs dans ${(s.ruin*100).toFixed(0)}% des vies. Baisse le risque par trade.`;
  } else if(s.dd > .4){
    ok=false; msg = "Tu survis, mais avec des chutes que personne ne supporte psychologiquement. Baisse encore.";
  } else {
    ok=true; msg = "Avantage positif, ruine quasi nulle, chutes tenables. C'est un plan.";
  }
  V.style.background = ok?'rgba(33,227,155,.08)':'rgba(255,59,107,.08)';
  V.style.border = '1px solid ' + (ok?'rgba(33,227,155,.3)':'rgba(255,59,107,.3)');
  V.style.color = ok?'var(--green)':'var(--red)';
  V.textContent = msg;

  const cv = $('#planChart'); const {ctx,w,h} = fitCanvas(cv);
  const pad = 20, gut = 44;
  const L = v => Math.log10(Math.max(v,100));
  const mx = Math.max(planStats.p90*1.4, 30000);
  const mnL = L(100), mxL = L(mx);

  // Axe vertical par décades
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  for(let e=2; e<=Math.ceil(mxL); e++){
    const y = h-pad - ((e-mnL)/(mxL-mnL))*(h-pad*2);
    if(y < pad-2 || y > h-pad+2) continue;
    ctx.beginPath(); ctx.moveTo(gut,crisp(y)); ctx.lineTo(w,crisp(y)); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.75)'; ctx.textAlign='right';
    ctx.fillText(axMoney(10**e)+' €', gut-6, Math.round(y));
  }
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';

  // Zone de ruine
  const yR = h-pad - ((L(200)-mnL)/(mxL-mnL))*(h-pad*2);
  ctx.fillStyle='rgba(255,59,107,.07)';
  ctx.fillRect(gut, yR, w-gut, h-pad-yR);

  // Ligne de départ
  const y0 = h-pad - ((L(10000)-mnL)/(mxL-mnL))*(h-pad*2);
  ctx.setLineDash([4,4]); ctx.strokeStyle='rgba(232,239,255,.30)';
  ctx.beginPath(); ctx.moveTo(gut,y0); ctx.lineTo(w,y0); ctx.stroke(); ctx.setLineDash([]);

  // 40 vies parallèles, tracées en fines lignes lissées.
  // Les mortes passent DERRIÈRE les vivantes pour rester lisibles.
  const sorted = [...planCurves].sort((a,b)=>
    (a[a.length-1]>200?1:0) - (b[b.length-1]>200?1:0));
  sorted.forEach(c=>{
    const d = c.map(L);
    const alive = c[c.length-1] > 200;
    ctx.globalAlpha = alive ? .34 : .22;
    drawSmooth(ctx, d, w, h,
      {color: alive?'#21E39B':'#FF3B6B', min:mnL, max:mxL, pad, gutter:gut,
       fill:false, width:1, glow:false, tension:.3});
  });
  ctx.globalAlpha = 1;

  // La trajectoire médiane par-dessus : c'est celle que le joueur doit lire.
  if(planCurves.length){
    const len = Math.min(...planCurves.map(c=>c.length));
    const med = [];
    for(let i=0;i<len;i++){
      const col = planCurves.map(c=>c[i]).sort((a,b)=>a-b);
      med.push(col[col.length>>1]);
    }
    drawSmooth(ctx, med.map(L), w, h,
      {color:'#22E0FF', min:mnL, max:mxL, pad, gutter:gut, fill:false, width:2.4, tension:.3});
    ctx.fillStyle='#22E0FF'; ctx.font='600 9px ui-monospace,monospace';
    ctx.fillText('——— trajectoire médiane', gut+8, pad+10);
  }
  ctx.fillStyle='rgba(232,239,255,.45)'; ctx.font='9px ui-monospace,monospace';
  ctx.fillText('10 000 € — départ', gut+8, y0-5);
}

/* ─────────── §9 DÉFI ULTIME ─────────── */

const CH = {risk:2, edge:2, running:false, i:0, traders:[],
            curve:[], band:[], alive:[], dots:[]};

// Grille des 500 traders
const survEl = $('#survivors');
for(let i=0;i<500;i++){
  const d = document.createElement('div'); d.className='dot';
  survEl.appendChild(d); CH.dots.push(d);
}

$('#chRisk').oninput = e => { CH.risk = +e.target.value; $('#chRiskV').textContent = CH.risk+'%'; Sound.play('tick'); };
$('#chEdge').oninput = e => { CH.edge = +e.target.value; $('#chEdgeV').textContent = (CH.edge>0?'+':'')+CH.edge+'%'; Sound.play('tick'); };

$('#chRun').onclick = () => {
  // 500 traders identiques : même plan, chances différentes.
  CH.traders = Array.from({length:500}, ()=>({cap:10000, peak:10000, dd:0, alive:true}));
  CH.curve = [10000]; CH.band = [[10000,10000]]; CH.alive = [500];
  CH.i = 0; CH.running = true;
  $('#chVerdict').style.display='none';
  CH.dots.forEach(d=>d.style.background='var(--green)');
  Sound.play('click');
  toast('1 000 trades. 500 traders. Même plan.');
};

/** Avance l'épreuve de quelques trades par frame (fluide même sur machine modeste). */
function chStep(){
  if(!CH.running) return;
  // 1 trade par frame ≈ 1 000 trades en ~17 s : chaque carré qui s'éteint est visible.
  const STEPS = 1;
  for(let s=0; s<STEPS && CH.i<1000; s++, CH.i++){
    // win-rate déduit de l'avantage choisi (R:R fixé à 1.8)
    const rr = 1.8;
    const wr = clamp((1 + CH.edge/100 - 0) / (1+rr) + .01*CH.edge, .05, .95);
    CH.traders.forEach(t=>{
      if(!t.alive) return;
      const risk = t.cap * CH.risk/100;
      t.cap += (Math.random()<wr ? risk*rr : -risk) - risk*.03;
      t.cap = Math.max(0, t.cap);
      t.peak = Math.max(t.peak, t.cap);
      t.dd = Math.max(t.dd, (t.peak-t.cap)/t.peak);
      if(t.cap <= 200) t.alive = false;
    });
    // On enregistre la DISPERSION de la cohorte, pas seulement la médiane :
    // c'est l'écart entre les traders qui raconte l'histoire.
    const all = CH.traders.map(t=>t.cap).sort((a,b)=>a-b);
    CH.curve.push(all[all.length>>1]);
    CH.band.push([all[Math.floor(500*.1)], all[Math.floor(500*.9)]]);
    CH.alive.push(CH.traders.filter(t=>t.alive).length);
  }

  // mise à jour de la grille (une seule écriture par point)
  CH.traders.forEach((t,i)=>{
    const c = t.alive ? 'var(--green)' : 'var(--red)';
    if(CH.dots[i]._c !== c){ CH.dots[i].style.background = c; CH.dots[i]._c = c; }
  });

  const alive = CH.traders.filter(t=>t.alive);
  const rate = alive.length/500;
  const meds = alive.map(t=>t.cap).sort((a,b)=>a-b);
  const avgDD = CH.traders.reduce((a,t)=>a+t.dd,0)/500;

  $('#chKpi').innerHTML = [
    ['Trades joués', CH.i, 'sur 1 000', 'var(--ink)'],
    ['Encore en vie', alive.length+' / 500', (rate*100).toFixed(0)+'%',
      rate>.8?'var(--green)':rate>.4?'var(--amber)':'var(--red)'],
    ['Capital médian', meds.length?money(meds[meds.length>>1]):'0 €', 'des survivants',
      'var(--cyan)'],
    ['Chute moyenne', '−'+(avgDD*100).toFixed(0)+'%', 'du sommet',
      avgDD>.5?'var(--red)':'var(--amber)'],
  ].map(([k,v,h,c])=>`<div class="kpi"><div class="k">${k}</div>
    <div class="v" style="font-size:19px;color:${c}">${v}</div><div class="h">${h}</div></div>`).join('');

  if(CH.i >= 1000){
    CH.running = false;
    const V = $('#chVerdict'); V.style.display='block';
    const ok = rate > .8;
    V.style.background = ok?'rgba(33,227,155,.08)':'rgba(255,59,107,.08)';
    V.style.border = '1px solid ' + (ok?'rgba(33,227,155,.3)':'rgba(255,59,107,.3)');
    V.style.color = ok?'var(--green)':'var(--red)';
    V.textContent = rate>.9
      ? `${alive.length} traders sur 500 sont encore là après 1 000 trades. Tu as compris : l'objectif n'était jamais le rendement. C'était de rester à la table.`
      : rate>.5
      ? `La moitié a disparu. Ton avantage était réel — ta taille de position ne l'était pas.`
      : `${500-alive.length} traders effacés. Ils avaient exactement ton plan. La différence n'était pas le talent : c'était la chance, et ton risque l'a amplifiée.`;
    Sound.play(ok?'win':'lose');
  }
}

function drawCh(){
  const cv = $('#chChart'); const {ctx,w,h} = fitCanvas(cv);
  const pad=20, gut=44;
  if(CH.curve.length<2){
    grid(ctx,w,h,pad);
    ctx.fillStyle='rgba(114,134,168,.5)'; ctx.font='12px system-ui'; ctx.textAlign='center';
    ctx.fillText('Règle ton risque. Lance l\'épreuve.', w/2, h/2);
    ctx.textAlign='left'; return;
  }
  const L = v => Math.log10(Math.max(v,100));
  const med = CH.curve.map(L);
  const hi = CH.band.map(b=>L(b[1])), lo = CH.band.map(b=>L(b[0]));
  const mnL = Math.min(L(200), ...lo), mxL = Math.max(...hi, L(20000));
  const rg = (mxL-mnL)||1;
  const iw = w-gut;
  const Y = v => h-pad - ((clamp(v,mnL,mxL)-mnL)/rg)*(h-pad*2);
  const X = i => gut + (i/(CH.curve.length-1))*iw;

  // Axe vertical par décades
  ctx.strokeStyle='rgba(120,160,255,.07)'; ctx.lineWidth=1;
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  for(let e=2; e<=Math.ceil(mxL); e++){
    const y = Y(e);
    if(y<pad-2 || y>h-pad+2) continue;
    ctx.beginPath(); ctx.moveTo(gut,crisp(y)); ctx.lineTo(w,crisp(y)); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.75)'; ctx.textAlign='right';
    ctx.fillText(axMoney(10**e)+' €', gut-6, Math.round(y));
  }
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';

  // Zone de ruine
  const yR = Y(L(200));
  ctx.fillStyle='rgba(255,59,107,.07)'; ctx.fillRect(gut, yR, iw, h-pad-yR);

  // Bande 10e–90e centile : l'écart entre le chanceux et le malchanceux.
  ctx.beginPath();
  hi.forEach((v,i)=> i? ctx.lineTo(X(i),Y(v)) : ctx.moveTo(X(i),Y(v)));
  for(let i=lo.length-1;i>=0;i--) ctx.lineTo(X(i), Y(lo[i]));
  ctx.closePath();
  ctx.fillStyle='rgba(34,224,255,.10)'; ctx.fill();
  ctx.strokeStyle='rgba(34,224,255,.22)'; ctx.lineWidth=1; ctx.stroke();

  // Ligne de départ
  const y0 = Y(L(10000));
  ctx.setLineDash([4,4]); ctx.strokeStyle='rgba(232,239,255,.30)';
  ctx.beginPath(); ctx.moveTo(gut,y0); ctx.lineTo(w,y0); ctx.stroke(); ctx.setLineDash([]);

  // Médiane lissée
  drawSmooth(ctx, med, w, h,
    {color:'#22E0FF', min:mnL, max:mxL, pad, gutter:gut, fill:false, width:2.4, tension:.3});

  // Courbe des survivants (0–500) sur son propre repère, en ambre.
  if(CH.alive.length>1){
    ctx.beginPath();
    CH.alive.forEach((a,i)=>{
      const y = h-pad - (a/500)*(h-pad*2);
      i? ctx.lineTo(X(i),y) : ctx.moveTo(X(i),y);
    });
    ctx.strokeStyle='rgba(255,176,58,.85)'; ctx.lineWidth=1.6;
    ctx.setLineDash([3,3]); ctx.stroke(); ctx.setLineDash([]);
  }

  // Légende
  ctx.font='600 9px ui-monospace,monospace'; ctx.textBaseline='middle';
  ctx.fillStyle='#22E0FF'; ctx.fillRect(gut+8, pad+7, 14, 2);
  ctx.fillText('capital médian', gut+27, pad+8);
  ctx.fillStyle='#FFB03A'; ctx.fillRect(gut+8, pad+20, 14, 2);
  ctx.fillText('traders encore en vie', gut+27, pad+21);
  ctx.textBaseline='alphabetic';
  ctx.fillStyle='rgba(114,134,168,.6)'; ctx.textAlign='right';
  ctx.fillText(CH.i+' / 1000 trades', w-6, h-6); ctx.textAlign='left';
}

/* ─────────── §10 TERMINAL COMPLET ─────────── */
/*
   Simulateur réaliste. Ce qui le distingue de l'onglet "Le vrai trading" :
   - un CARNET D'ORDRES vivant : ton ordre consomme la liquidité niveau par niveau
   - le SLIPPAGE en découle mécaniquement (il n'est pas une constante inventée)
   - ordres marché ET limite, stop-loss, take-profit
   - multi-unités de temps (agrégation réelle des bougies 1m)
   - indicateurs : EMA, Bollinger, RSI, volume
   - outils de dessin persistants ancrés au temps/prix
*/
const X = {
  // --- marché ---
  px:100, tick:0, speed:1, playing:true,
  interval:1200, _spd:1,   // rythme posé par défaut
  m1:[],                 // bougies 1 minute (source de vérité)
  live:null, ticksIn:0, TICKS:5,
  tf:1,                  // unité de temps affichée
  type:'candle',
  ind:{ema:true, bb:false, vol:true, rsi:false},
  // --- carnet ---
  book:{bids:[], asks:[]},
  // --- compte ---
  START:10000,           // patrimoine de départ, référence des gains
  cash:10000, pos:0, avg:0, realized:0,
  orders:[],             // {id,side,type,px,qty,kind:'limit'|'stop'|'tp'}
  fills:[],
  nextId:1,
  // --- dessins ---
  tool:'cross', draws:[], drawing:null,
  mouse:{x:0,y:0,in:false},
  // --- géométrie du dernier rendu (pour convertir pixels <-> prix) ---
  geo:null
};

/* --- Actifs négociables : chacun a sa volatilité (vol) et sa dérive (dr) --- */
const XASSETS = [
  {sym:'NOVA', nm:'Nova Dynamics · action', px:184.20, vol:1.0, dr:.04,  dec:2, tick:.01},
  {sym:'HELX', nm:'Helix Bio · action',     px: 62.40, vol:1.7, dr:.02,  dec:2, tick:.01},
  {sym:'ORBT', nm:'Orbital Corp · action',  px:341.80, vol:.8,  dr:.05,  dec:2, tick:.05},
  {sym:'BTC',  nm:'Bitcoin · crypto',       px:68420,  vol:3.4, dr:.03,  dec:0, tick:1},
  {sym:'ETH',  nm:'Ethereum · crypto',      px: 3180,  vol:3.8, dr:.01,  dec:1, tick:.1},
  {sym:'SOL',  nm:'Solana · crypto',        px: 142.7, vol:5.0, dr:-.02, dec:2, tick:.01},
  {sym:'CAC',  nm:'CAC 40 · indice',        px: 7840,  vol:.5,  dr:.03,  dec:1, tick:.5},
  {sym:'GOLD', nm:'Or · once',              px: 2380,  vol:.55, dr:.02,  dec:1, tick:.1},
  {sym:'OIL',  nm:'Pétrole Brent · matière',px:  82.4, vol:1.7, dr:-.01, dec:2, tick:.01},
];
X.asset = XASSETS[0];
X.mode = 'live';
X.btIndex = 0;

/* --- Démarre le mode backtest : rejeu de l'historique réel AAPL --- */
function startBacktest(){
  X.mode = 'backtest';
  X.btIndex = 0;
  X.px = AAPL_DATA[0][3];
  X.tick = 0;
  X.m1 = []; X.live = null; X.ticksIn = 0;
  X.orders = []; X.fills = [];
  X.pos = 0; X.avg = 0; X.realized = 0; X.cash = X.START; X.fees = 0;
  X.trades = []; X.equityCurve = [X.START];
  X.draws = [];
  // pré-charge une fenêtre initiale pour que le graphe ne soit pas vide au départ
  const warmup = 40;
  for(let i=0;i<warmup && i<AAPL_DATA.length;i++){
    const [o,h,l,c,v]=AAPL_DATA[i];
    X.m1.push({t:i,o,h,l,c,v:v/10});
  }
  X.btIndex = warmup;
  X.px = +AAPL_DATA[warmup-1][3].toFixed(2);
  X.asset = {sym:'AAPL', nm:`Apple · réel ${AAPL_START} → ${AAPL_END}`, vol:1, dr:0, dec:2, tick:.01};
  buildBook();
  const nm=document.getElementById('xAssetNm');
  if(nm) nm.textContent = X.asset.nm;
}

/* --- Amorçage de l'historique 1m pour un actif donné --- */
function seedAsset(a){
  X.asset = a;
  X.px = a.px;
  X.tick = 0;
  X.m1 = []; X.live = null; X.ticksIn = 0;
  X.orders = []; X.fills = [];
  X.pos = 0; X.avg = 0; X.realized = 0; X.cash = X.START;
  X.trades = []; X.equityCurve = [X.START]; X.fees = 0;
  X.draws = [];
  let p = a.px;
  const step = a.vol*.0022;   // volatilité propre à l'actif
  for(let i=0;i<400;i++){
    const o=p; let hi=o, lo=o, c=o;
    for(let k=0;k<X.TICKS;k++){ c*=(1+gauss()*step); hi=Math.max(hi,c); lo=Math.min(lo,c); }
    X.m1.push({t:i, o, h:hi, l:lo, c, v:Math.abs(gauss())*40+15});
    p=c;
  }
  X.px = +p.toFixed(a.dec);
  buildBook();
}
seedAsset(XASSETS[0]);

/* --- Remplit le sélecteur d'actifs et gère le changement --- */
(function initAssetPicker(){
  const sel = document.getElementById('xAsset');
  if(!sel) return;
  sel.innerHTML = XASSETS.map((a,i)=>`<option value="${i}">${a.sym}</option>`).join('');
  const nm = document.getElementById('xAssetNm');
  if(nm) nm.textContent = XASSETS[0].nm;
  sel.onchange = ()=>{
    if(X.mode==='backtest') return;   // en backtest, l'actif est imposé (AAPL réel)
    const a = XASSETS[+sel.value];
    seedAsset(a);
    if(nm) nm.textContent = a.nm;
    if(typeof toast==='function') toast(`${a.sym} — position et ordres réinitialisés`);
    renderBook(); renderPad();
  };

  // Sélecteur de mode Libre / Backtest
  const modeSel = document.getElementById('xMode');
  if(modeSel){
    modeSel.onchange = ()=>{
      if(modeSel.value==='backtest'){
        startBacktest();
        sel.disabled = true; sel.style.opacity = .4;
        const ra=document.getElementById('xRunAll'); if(ra) ra.style.display='';
        if(typeof toast==='function') toast('Backtest AAPL 2015-2017. Chaque pas = 1 jour de bourse réel.');
      } else {
        X.mode = 'live';
        sel.disabled = false; sel.style.opacity = 1;
        const ra=document.getElementById('xRunAll'); if(ra) ra.style.display='none';
        seedAsset(XASSETS[+sel.value]);
        if(nm) nm.textContent = XASSETS[+sel.value].nm;
        if(typeof toast==='function') toast('Mode libre — marché simulé.');
      }
      renderBook(); renderPad();
    };
  }
})();

/** Construit un carnet plausible autour du prix : liquidité décroissante. */
function buildBook(){
  const a = X.asset || {tick:.01, dec:2};
  const tickSz = a.tick, LV = 10, dec = a.dec;
  const bids=[], asks=[];
  // spread réaliste : 1 à 3 ticks
  const half = tickSz * (1 + Math.floor(Math.random()*2));
  for(let i=0;i<LV;i++){
    // la quantité grossit avec la distance : le marché est plus épais loin du prix
    const depth = (1 + i*.55);
    bids.push({p: +(X.px - half - i*tickSz).toFixed(dec),
               q: Math.round((60 + Math.abs(gauss())*90) * depth)});
    asks.push({p: +(X.px + half + i*tickSz).toFixed(dec),
               q: Math.round((60 + Math.abs(gauss())*90) * depth)});
  }
  X.book.bids = bids; X.book.asks = asks;
}
buildBook();

/**
 * Exécute un ordre AU MARCHÉ contre le carnet, niveau par niveau.
 * C'est ici que naît le slippage : si ta taille dépasse le premier niveau,
 * tu paies les niveaux suivants, plus chers. Retourne {avgPx, filled}.
 */
function matchMarket(side, qty){
  const levels = side>0 ? X.book.asks : X.book.bids;   // acheter mange les ventes
  let left = qty, cost = 0, filled = 0;
  for(const lv of levels){
    if(left<=0) break;
    const take = Math.min(left, lv.q);
    cost += take * lv.p; filled += take; left -= take;
    lv.q -= take;                                       // le carnet se creuse vraiment
  }
  if(!filled) return null;
  // Le prix de marché suit l'impact : on a consommé de la liquidité.
  const last = side>0 ? X.book.asks : X.book.bids;
  const consumed = last.filter(l=>l.q<=0).length;
  if(consumed) X.px = levels[Math.min(consumed, levels.length-1)].p;
  return {avgPx: cost/filled, filled};
}

/** Applique une exécution au compte (position moyenne pondérée). */
function applyFill(side, qty, px, tag){
  const notional = qty*px;
  if(X.pos === 0 || Math.sign(X.pos) === side){
    // ouverture ou renforcement : moyenne pondérée
    X.avg = (Math.abs(X.pos)*X.avg + notional) / (Math.abs(X.pos)+qty);
    X.pos += side*qty;
  } else {
    // réduction ou retournement
    const closing = Math.min(qty, Math.abs(X.pos));
    const pnl = closing * (px - X.avg) * Math.sign(X.pos);
    X.realized += pnl;
    // Journal : on enregistre le résultat de la portion clôturée
    X.trades = X.trades || [];
    X.trades.push({
      dir: X.pos>0 ? 'long' : 'short',
      qty: closing,
      entry: X.avg,
      exit: px,
      pnl: pnl,
      t: Date.now()
    });
    X.pos += side*qty;
    if(Math.sign(X.pos)===side && X.pos!==0) X.avg = px;   // retournement
    if(X.pos === 0) X.avg = 0;
  }
  // Frais de courtage réalistes : 0,05 % du notionnel, minimum 1 €.
  const fee = Math.max(1, notional*0.0005);
  X.fees = (X.fees||0) + fee;
  X.realized -= fee;                                         // les frais rognent le résultat
  X.fills.unshift({side, qty, px, tag, t:Date.now()});
  if(X.fills.length>7) X.fills.pop();
  Sound.play(side>0?'up':'down');
}

/** Passe un ordre depuis le panneau. */
function submit(side){
  const qty = Math.max(1, +$('#xQty').value||0);
  const ot = $('#xOType button.on').dataset.ot;

  if(ot === 'limit'){
    const lp = +$('#xLimit').value;
    if(!lp) return toast('Renseigne un prix limite.');
    X.orders.push({id:X.nextId++, side, qty, px:lp, kind:'limit'});
    toast(`Ordre limite ${side>0?'achat':'vente'} ${qty} @ ${fmt(lp,2)}`);
  } else {
    const r = matchMarket(side, qty);
    if(!r) return toast('Pas assez de liquidité au carnet.');
    applyFill(side, r.filled, r.avgPx, 'marché');
    // Le slippage devient VISIBLE : on compare au meilleur prix affiché.
    const best = side>0 ? X.book.asks[0].p : X.book.bids[0].p;
    const slip = Math.abs(r.avgPx - best) * r.filled;
    toast(`Exécuté ${r.filled} @ ${fmt(r.avgPx,2)}` +
          (slip>.5 ? ` · slippage ${money(slip)}` : ''));
  }
  // Stop et cible attachés à la position
  attachExits();
  buildBook(); renderPad();
}

/** (Re)pose les ordres stop / take-profit d'après le panneau. */
function attachExits(){
  X.orders = X.orders.filter(o=>o.kind==='limit');
  if(!X.pos) return;
  const side = -Math.sign(X.pos), qty = Math.abs(X.pos);
  if($('#xUseSL').checked){
    const p = +$('#xSL').value;
    if(p) X.orders.push({id:X.nextId++, side, qty, px:p, kind:'stop'});
  }
  if($('#xUseTP').checked){
    const p = +$('#xTP').value;
    if(p) X.orders.push({id:X.nextId++, side, qty, px:p, kind:'tp'});
  }
}

/** Vérifie les déclenchements à chaque tick. */
function checkOrders(){
  const done = [];
  X.orders.forEach(o=>{
    let hit = false;
    if(o.kind==='limit') hit = o.side>0 ? X.px<=o.px : X.px>=o.px;
    if(o.kind==='stop')  hit = o.side>0 ? X.px>=o.px : X.px<=o.px;
    if(o.kind==='tp')    hit = o.side>0 ? X.px<=o.px : X.px>=o.px;
    if(!hit) return;
    // Un stop s'exécute AU MARCHÉ : il subit le slippage, comme dans la vraie vie.
    const r = o.kind==='stop' ? matchMarket(o.side, o.qty) : {avgPx:o.px, filled:o.qty};
    if(r){ applyFill(o.side, r.filled, r.avgPx, o.kind); done.push(o.id); }
    if(o.kind==='stop') toast('Stop touché — exécuté au marché, pas à ton prix.');
    if(o.kind==='tp') toast('Cible atteinte.');
  });
  if(done.length){
    X.orders = X.orders.filter(o=>!done.includes(o.id));
    if(X.pos===0) X.orders = X.orders.filter(o=>o.kind==='limit');
  }
}

/* --- Agrégation multi-unités de temps : de vraies bougies, pas un zoom --- */
function agg(tf){
  if(tf===1) return X.m1;
  const out=[];
  for(let i=0;i<X.m1.length;i+=tf){
    const grp = X.m1.slice(i, i+tf);
    if(!grp.length) break;
    out.push({t:grp[0].t, o:grp[0].o, c:grp[grp.length-1].c,
      h:Math.max(...grp.map(g=>g.h)), l:Math.min(...grp.map(g=>g.l)),
      v:grp.reduce((a,g)=>a+g.v,0)});
  }
  return out;
}

/* --- Indicateurs --- */
function emaOf(arr, period){
  const k=2/(period+1); let prev=arr[0]; 
  return arr.map((v,i)=> prev = i? v*k+prev*(1-k) : v);
}
function bbOf(arr, period=20, mult=2){
  return arr.map((_,i)=>{
    const s = arr.slice(Math.max(0,i-period+1), i+1);
    const m = s.reduce((a,b)=>a+b,0)/s.length;
    const sd = Math.sqrt(s.reduce((a,b)=>a+(b-m)**2,0)/s.length);
    return {m, u:m+sd*mult, d:m-sd*mult};
  });
}
function rsiOf(arr, period=14){
  let g=0, l=0; const out=[50];
  for(let i=1;i<arr.length;i++){
    const d = arr[i]-arr[i-1];
    const up = Math.max(0,d), dn = Math.max(0,-d);
    if(i<=period){ g+=up/period; l+=dn/period; }
    else { g=(g*(period-1)+up)/period; l=(l*(period-1)+dn)/period; }
    out.push(l===0?100:100-100/(1+g/l));
  }
  return out;
}

/* --- Pas de simulation --- */
function xStep(){
  if(!X.playing) return;

  // ===== MODE BACKTEST : on rejoue les vraies bougies, une par pas =====
  if(X.mode==='backtest'){
    if(X.btIndex >= AAPL_DATA.length){
      X.playing = false;
      showBacktestReport();
      return;
    }
    const bar = AAPL_DATA[X.btIndex++];          // [o,h,l,c,vMille]
    const [o,h,l,c,v] = bar;
    X.px = +c.toFixed(2);
    X.m1.push({t:X.m1.length, o, h, l, c, v:v/10});
    if(X.m1.length>600) X.m1.shift();
    // courbe d'équité pour le drawdown
    const upnl = X.pos ? (X.px - X.avg)*X.pos : 0;
    X.equityCurve = X.equityCurve || [X.START];
    X.equityCurve.push(X.cash + X.realized + upnl);
    buildBook();
    checkOrders();
    return;
  }

  // ===== MODE LIBRE : marché simulé =====
  const a = X.asset || {vol:1, dr:0, dec:2};
  for(let s=0; s<X.speed; s++){
    X.tick++;
    const regime = Math.sin(X.tick/400)*.02;
    const drift = (a.dr||0)*.00004;          // légère tendance de fond propre à l'actif
    X.px *= (1 + regime/100 + drift + gauss()*.0022*(a.vol||1));
    X.px = +X.px.toFixed(a.dec);

    if(!X.live){ X.live={t:X.m1.length, o:X.px, h:X.px, l:X.px, c:X.px, v:0}; X.ticksIn=0; }
    X.live.c=X.px; X.live.h=Math.max(X.live.h,X.px); X.live.l=Math.min(X.live.l,X.px);
    X.live.v += Math.abs(gauss())*7+2;
    X.ticksIn++;
    if(X.ticksIn>=X.TICKS){
      X.m1.push(X.live); if(X.m1.length>600) X.m1.shift();
      X.live=null;
    }
    buildBook();
    checkOrders();
    maybeNews();
  }
}

/* --- Événements de marché : chocs soudains + bandeau d'info --- */
const XNEWS = {
  cooldown: 0,
  bull: [
    "Résultats trimestriels au-dessus des attentes",
    "Relèvement de la recommandation par un analyste",
    "Rachat d'actions annoncé",
    "Contrat majeur signé",
    "Inflation plus basse que prévu — marché soulagé",
  ],
  bear: [
    "Avertissement sur résultats",
    "Enquête réglementaire ouverte",
    "Dégradation de la note de crédit",
    "Résultats décevants — la direction inquiète",
    "Tensions géopolitiques — repli général",
  ],
};
function maybeNews(){
  if(X.mode==='backtest') return;   // en backtest, seules les vraies bougies parlent
  if(XNEWS.cooldown>0){ XNEWS.cooldown--; return; }
  // ~1 chance sur 320 ticks : événement rare mais marquant
  if(Math.random() > 1/320) return;
  const bull = Math.random() > 0.5;
  const mag = (0.6 + Math.random()*2.4) / 100 * (X.asset?.vol||1);  // choc proportionnel à la volatilité
  X.px *= bull ? (1+mag) : (1-mag);
  X.px = +X.px.toFixed(X.asset?.dec ?? 2);
  const pool = bull ? XNEWS.bull : XNEWS.bear;
  const msg = pool[(Math.random()*pool.length)|0];
  const el = document.getElementById('xNews');
  if(el){
    el.textContent = `⚡ ${X.asset?.sym||''} · ${msg} (${bull?'+':'−'}${(mag*100).toFixed(1)}%)`;
    el.style.color = bull ? 'var(--green,#2ecc71)' : 'var(--red,#ff4d4d)';
    el.style.opacity = '1';
    clearTimeout(XNEWS._t);
    XNEWS._t = setTimeout(()=>{ el.style.opacity='0'; }, 4200);
  }
  if(typeof Sound!=='undefined') Sound.play(bull?'up':'down');
  XNEWS.cooldown = 200;   // pas deux chocs coup sur coup
}

/* --- Bilan de fin de backtest : rapport de performance --- */
function showBacktestReport(){
  // clôturer une éventuelle position ouverte au dernier prix (mark-to-market)
  if(X.pos){
    const side=-Math.sign(X.pos), qty=Math.abs(X.pos);
    applyFill(side, qty, X.px, 'clôture finale');
  }
  const trades = X.trades || [];
  const wins = trades.filter(t=>t.pnl>0);
  const losses = trades.filter(t=>t.pnl<=0);
  const eq = X.cash + X.realized;
  const ret = eq - X.START;
  const retPct = ret / X.START * 100;
  const winRate = trades.length ? wins.length/trades.length*100 : 0;
  const avgWin = wins.length ? wins.reduce((a,t)=>a+t.pnl,0)/wins.length : 0;
  const avgLoss = losses.length ? losses.reduce((a,t)=>a+t.pnl,0)/losses.length : 0;
  const bestT = trades.reduce((m,t)=>t.pnl>m?t.pnl:m, -Infinity);
  const worstT = trades.reduce((m,t)=>t.pnl<m?t.pnl:m, Infinity);
  // drawdown max sur la courbe d'équité
  let peak=-Infinity, maxDD=0;
  (X.equityCurve||[X.START]).forEach(v=>{ peak=Math.max(peak,v); maxDD=Math.max(maxDD,(peak-v)/peak*100); });
  // performance "buy & hold" de référence sur la même période
  const bh = (AAPL_DATA[AAPL_DATA.length-1][3]/AAPL_DATA[0][3]-1)*100;

  const g = c => c>=0 ? 'var(--green,#2ecc71)' : 'var(--red,#ff4d4d)';
  const stat = (k,v,col) => `<div><div style="font-size:10px;color:var(--ink-dim);text-transform:uppercase;letter-spacing:1px">${k}</div>
    <div style="font-size:17px;font-weight:700;color:${col||'var(--ink,#e8eef5)'}">${v}</div></div>`;

  document.getElementById('btStats').innerHTML = [
    stat('Rendement', `${ret>=0?'+':'−'}${money(Math.abs(ret))} · ${ret>=0?'+':'−'}${fmt(Math.abs(retPct),1)} %`, g(ret)),
    stat('Achat & conservation', `${bh>=0?'+':'−'}${fmt(Math.abs(bh),1)} %`, g(bh)),
    stat('Trades', trades.length, null),
    stat('Trades gagnants', `${fmt(winRate,0)} %`, winRate>=50?'var(--green)':'var(--amber,#ffb020)'),
    stat('Gain moyen', `+${money(avgWin)}`, 'var(--green)'),
    stat('Perte moyenne', money(avgLoss), 'var(--red)'),
    stat('Meilleur trade', isFinite(bestT)?`+${money(bestT)}`:'—', 'var(--green)'),
    stat('Pire trade', isFinite(worstT)?money(worstT):'—', 'var(--red)'),
    stat('Frais payés', money(X.fees||0), 'var(--amber)'),
    stat('Drawdown max', `−${fmt(maxDD,1)} %`, 'var(--red)'),
  ].join('');

  const verdict = document.getElementById('btVerdict');
  if(ret>0 && retPct>bh){ verdict.textContent='Tu as battu le marché.'; verdict.style.color='var(--green)'; }
  else if(ret>0){ verdict.textContent='En profit, mais sous le marché.'; verdict.style.color='var(--amber,#ffb020)'; }
  else { verdict.textContent='Perte sur la période.'; verdict.style.color='var(--red)'; }

  // note pédagogique honnête
  let note;
  if(retPct<bh && bh>0){
    note = `Sur cette période, Apple a progressé de ${fmt(bh,1)} %. En restant simplement investi sans rien faire, tu aurais fait mieux que ton trading actif — c'est le cas pour la grande majorité des traders particuliers.`;
  } else if(ret<0){
    note = `Tes frais (${money(X.fees||0)}) et le timing des entrées/sorties ont pesé. Rejoue la même période en changeant de stratégie pour comparer.`;
  } else {
    note = `Beau résultat. Vérifie quand même ton drawdown max (−${fmt(maxDD,1)} %) : c'est la pire perte latente traversée. Une stratégie n'est bonne que si tu aurais tenu psychologiquement ce creux.`;
  }
  document.getElementById('btNote').textContent = note;

  document.getElementById('btReport').style.display = 'flex';
  if(typeof toast==='function') toast('Backtest terminé.');
}
document.getElementById('btClose').onclick = ()=>{
  document.getElementById('btReport').style.display='none';
};

/* --- Rendu du carnet --- */
function renderBook(){
  const mxQ = Math.max(...X.book.bids.map(b=>b.q), ...X.book.asks.map(a=>a.q));
  const row = (l,cls) => `<div class="brow ${cls}" data-p="${l.p}">
    <i style="width:${(l.q/mxQ*100).toFixed(0)}%"></i>
    <span class="p">${fmt(l.p,2)}</span><span class="q">${l.q}</span></div>`;
  // Les ventes s'affichent du plus haut au plus bas : le prix monte vers le haut.
  $('#xAsks').innerHTML = [...X.book.asks].reverse().map(a=>row(a,'ask')).join('');
  $('#xBids').innerHTML = X.book.bids.map(b=>row(b,'bid')).join('');

  const sp = X.book.asks[0].p - X.book.bids[0].p;
  $('#xSpread').textContent = `spread ${fmt(sp,2)} · ${fmt(sp/X.px*10000,1)} pdb`;

  // Déséquilibre : plus d'acheteurs ou plus de vendeurs ?
  const bq = X.book.bids.reduce((a,b)=>a+b.q,0), aq = X.book.asks.reduce((a,b)=>a+b.q,0);
  const r = bq/(bq+aq);
  $('#xImb').style.width = (r*100).toFixed(0)+'%';
  $('#xImbT').textContent = `acheteurs ${(r*100).toFixed(0)}% · vendeurs ${(100-r*100).toFixed(0)}%`;

  // Cliquer un prix du carnet le recopie dans l'ordre limite
  $$('#xAsks .brow, #xBids .brow').forEach(el=>el.onclick=()=>{
    $('#xLimit').value = el.dataset.p;
    $$('#xOType button').forEach(b=>b.classList.toggle('on', b.dataset.ot==='limit'));
    $('#xLimitWrap').style.display='block';
    Sound.play('click');
  });
}

/* --- Rendu du panneau --- */
function renderPad(){
  const upnl = X.pos ? (X.px - X.avg)*X.pos : 0;
  const eq = X.cash + X.realized + upnl;

  /* --- Encart patrimoine ---
     "Investi" = ce que vaut la position AU PRIX D'ACHAT (ton engagement réel),
     pas sa valeur courante : sinon le montant investi bougerait tout seul
     alors que tu n'as rien fait. */
  const invested = Math.abs(X.pos) * X.avg;
  const gain = eq - X.START;
  const gainPct = gain / X.START * 100;
  const col = gain > 0 ? 'var(--green)' : gain < 0 ? 'var(--red)' : 'var(--ink)';

  animNum($('#wNow'), eq, v=>money(v));
  const g = $('#wGain');
  g.textContent = `${gain>=0?'+':'−'}${money(Math.abs(gain))} · ${gain>=0?'+':'−'}${fmt(Math.abs(gainPct),2)} %`;
  g.style.color = col;
  $('#wNow').style.color = col;

  $('#wStart').textContent = money(X.START);
  $('#wInv').textContent = money(invested);
  $('#wFree').textContent = money(Math.max(0, eq - invested));

  // Part du patrimoine engagée : le vrai indicateur de risque.
  const dep = eq>0 ? clamp(invested/eq, 0, 1) : 0;
  $('#wBar').style.width = (dep*100).toFixed(0)+'%';
  $('#wBar').style.background = dep>.5 ? 'var(--red)' : dep>.25 ? 'var(--amber)' : 'var(--green)';
  $('#wDeployT').textContent = `${(dep*100).toFixed(0)} % du patrimoine engagé`;
  $('#wDeployT').style.color = dep>.5 ? 'var(--red)' : 'var(--ink-dim)';

  $('#xPosTbl').innerHTML = X.pos ? `<tr>
    <td style="color:${X.pos>0?'var(--green)':'var(--red)'}">${X.pos>0?'LONG':'SHORT'}</td>
    <td>${Math.abs(X.pos)}</td><td>${fmt(X.avg,2)}</td>
    <td style="color:${upnl>=0?'var(--green)':'var(--red)'}">${upnl>=0?'+':''}${fmt(upnl,0)}€</td>
    </tr>` : '<tr><td style="color:var(--ink-dim)">aucune position</td></tr>';

  $('#xOrdTbl').innerHTML = X.orders.length ? X.orders.map(o=>`<tr>
    <td style="color:${o.kind==='stop'?'var(--red)':o.kind==='tp'?'var(--green)':'var(--cyan)'}">
      ${o.kind==='stop'?'STOP':o.kind==='tp'?'CIBLE':'LIMITE'}</td>
    <td>${o.side>0?'A':'V'}</td><td>${o.qty}</td><td>${fmt(o.px,2)}</td>
    <td><button class="x-btn" data-o="${o.id}">✕</button></td></tr>`).join('')
    : '<tr><td style="color:var(--ink-dim)">aucun ordre</td></tr>';
  $$('#xOrdTbl .x-btn').forEach(b=>b.onclick=()=>{
    X.orders = X.orders.filter(o=>o.id!==+b.dataset.o); renderPad(); Sound.play('click');
  });

  $('#xAcct').innerHTML = [
    ['Capital', money(eq), eq>=10000?'var(--green)':'var(--red)'],
    ['Réalisé', (X.realized>=0?'+':'')+money(X.realized), X.realized>=0?'var(--green)':'var(--red)'],
    ['Latent', (upnl>=0?'+':'')+money(upnl), upnl>=0?'var(--green)':'var(--red)'],
    ['Exposition', money(Math.abs(X.pos)*X.px), 'var(--ink)'],
    ['Frais payés', money(X.fees||0), 'var(--amber)'],
  ].map(([k,v,c])=>`<tr><td style="color:var(--ink-dim)">${k}</td>
    <td style="text-align:right;color:${c}">${v}</td></tr>`).join('');

  $('#xFills').innerHTML = X.fills.length ? X.fills.map(f=>`<tr>
    <td style="color:${f.side>0?'var(--green)':'var(--red)'}">${f.side>0?'ACH':'VEN'}</td>
    <td>${f.qty}</td><td>${fmt(f.px,2)}</td>
    <td style="color:var(--ink-dim)">${f.tag}</td></tr>`).join('')
    : '<tr><td style="color:var(--ink-dim)">—</td></tr>';

  // Risque encouru si le stop est touché
  const rk = $('#xRisk');
  const qty = +$('#xQty').value||0, sl = +$('#xSL').value, tp = +$('#xTP').value;
  if(qty && sl){
    const risk = Math.abs(X.px - sl)*qty;
    const rew = tp ? Math.abs(tp - X.px)*qty : 0;
    rk.innerHTML = `Risque <b style="color:var(--red);display:inline">${money(risk)}</b>
      · ${(risk/eq*100).toFixed(1)}% du capital` +
      (rew?` <br>Gain visé <b style="color:var(--green);display:inline">${money(rew)}</b>
      · ratio ${(rew/risk).toFixed(2)}:1`:'');
  } else rk.textContent = '';
}

/* --- Rendu du graphique --- */
function drawTerm(){
  const cv = $('#termChart');
  const {ctx,w,h} = fitCanvas(cv);

  const data = agg(X.tf);
  const list = X.live && X.tf===1 ? data.concat([X.live]) : data;
  const view = list.slice(-90);
  if(view.length<2) return;

  const gut=58, pad=16;
  const rsiH = X.ind.rsi ? 60 : 0;
  const volH = X.ind.vol ? Math.max(28, h*.12) : 0;
  const priceH = h - volH - rsiH - (rsiH?6:0);

  let mn=Math.min(...view.map(c=>c.l)), mx=Math.max(...view.map(c=>c.h));
  if(X.pos) { mn=Math.min(mn,X.avg); mx=Math.max(mx,X.avg); }
  X.orders.forEach(o=>{ mn=Math.min(mn,o.px); mx=Math.max(mx,o.px); });
  const mg=(mx-mn)*.08||1; mn-=mg; mx+=mg;
  const rg=mx-mn;
  const Y = v => pad + (mx-clamp(v,mn,mx))/rg*(priceH-pad*2);
  const iw = w-gut-8, cw = iw/view.length, bw = Math.max(1.5, cw*.62);
  const Xc = i => gut + i*cw + cw/2;
  X.geo = {gut,pad,priceH,mn,mx,rg,cw,iw,Y,Xc,n:view.length,first:list.length-view.length};

  // Grille + axe
  ctx.font='9px ui-monospace,monospace'; ctx.textBaseline='middle';
  ctx.strokeStyle='rgba(120,160,255,.06)'; ctx.lineWidth=1;
  for(let i=0;i<=5;i++){
    const v=mn+rg*i/5, y=crisp(Y(v));
    ctx.beginPath(); ctx.moveTo(gut,y); ctx.lineTo(w-8,y); ctx.stroke();
    ctx.fillStyle='rgba(114,134,168,.7)'; ctx.textAlign='right';
    ctx.fillText(fmt(v,2), gut-6, Math.round(Y(v)));
  }
  ctx.textAlign='left';

  // Volume
  if(X.ind.vol){
    const mxV=Math.max(...view.map(c=>c.v));
    view.forEach((c,i)=>{
      const vh=(c.v/mxV)*(volH-4);
      ctx.fillStyle = c.c>=c.o?'rgba(33,227,155,.28)':'rgba(255,59,107,.28)';
      ctx.fillRect(Xc(i)-bw/2, priceH+volH-vh, bw, vh);
    });
  }

  // Bollinger
  const closes = view.map(c=>c.c);
  if(X.ind.bb){
    const bb = bbOf(closes);
    ctx.beginPath();
    bb.forEach((b,i)=> i?ctx.lineTo(Xc(i),Y(b.u)):ctx.moveTo(Xc(i),Y(b.u)));
    for(let i=bb.length-1;i>=0;i--) ctx.lineTo(Xc(i),Y(bb[i].d));
    ctx.closePath(); ctx.fillStyle='rgba(169,123,255,.07)'; ctx.fill();
    [['u','rgba(169,123,255,.5)'],['d','rgba(169,123,255,.5)'],['m','rgba(169,123,255,.8)']]
    .forEach(([k,col])=>{
      ctx.beginPath();
      bb.forEach((b,i)=> i?ctx.lineTo(Xc(i),Y(b[k])):ctx.moveTo(Xc(i),Y(b[k])));
      ctx.strokeStyle=col; ctx.lineWidth=1; ctx.stroke();
    });
  }

  // Prix : bougies / ligne / aire
  if(X.type==='candle'){
    view.forEach((c,i)=>{
      const x=Xc(i), up=c.c>=c.o, col=up?'#21E39B':'#FF3B6B';
      const isLive = X.live && X.tf===1 && i===view.length-1;
      // Mèche : trait fin → doit tomber pile sur un pixel physique.
      const lw = Math.max(1, Math.round(bw*.14));
      ctx.strokeStyle=col; ctx.lineWidth=lw;
      const xw = crisp(x, lw);
      ctx.beginPath(); ctx.moveTo(xw, Math.round(Y(c.h))); ctx.lineTo(xw, Math.round(Y(c.l)));
      ctx.stroke();
      // Corps : rectangle aligné, sinon les bords bavent.
      const yo=Y(c.o), yc=Y(c.c);
      const top=Math.round(Math.min(yo,yc));
      const bh=Math.max(1, Math.round(Math.abs(yc-yo)));
      const bx=Math.round(x-bw/2), bwi=Math.max(1, Math.round(bw));
      if(isLive){ ctx.shadowColor=col; ctx.shadowBlur=9; }
      if(up){
        ctx.fillStyle='rgba(33,227,155,.22)'; ctx.fillRect(bx,top,bwi,bh);
        ctx.strokeStyle=col; ctx.lineWidth=1;
        ctx.strokeRect(crisp(bx,1), crisp(top,1), bwi, bh);
      } else { ctx.fillStyle=col; ctx.fillRect(bx,top,bwi,bh); }
      ctx.shadowBlur=0;
    });
  } else {
    const pts = closes.map((c,i)=>[Xc(i),Y(c)]);
    if(X.type==='area'){
      const g=ctx.createLinearGradient(0,0,0,priceH);
      g.addColorStop(0,'rgba(34,224,255,.35)'); g.addColorStop(1,'rgba(34,224,255,0)');
      ctx.beginPath(); ctx.moveTo(pts[0][0],priceH);
      pts.forEach(p=>ctx.lineTo(p[0],p[1]));
      ctx.lineTo(pts[pts.length-1][0],priceH); ctx.closePath();
      ctx.fillStyle=g; ctx.fill();
    }
    ctx.beginPath(); pts.forEach((p,i)=> i?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1]));
    ctx.strokeStyle='#22E0FF'; ctx.lineWidth=2; ctx.stroke();
  }

  // EMA
  if(X.ind.ema){
    [[9,'rgba(255,176,58,.9)'],[21,'rgba(34,224,255,.75)']].forEach(([p,col])=>{
      const e=emaOf(closes,p);
      ctx.beginPath(); e.forEach((v,i)=> i?ctx.lineTo(Xc(i),Y(v)):ctx.moveTo(Xc(i),Y(v)));
      ctx.strokeStyle=col; ctx.lineWidth=1.4; ctx.stroke();
    });
    ctx.fillStyle='rgba(255,176,58,.85)'; ctx.font='8px ui-monospace,monospace';
    ctx.fillText('EMA 9', gut+4, 11);
    ctx.fillStyle='rgba(34,224,255,.75)'; ctx.fillText('EMA 21', gut+42, 11);
  }

  // RSI en sous-graphe
  if(X.ind.rsi){
    const top = priceH+volH+6;
    const r = rsiOf(closes);
    const RY = v => top + (100-v)/100*(rsiH-8) + 4;
    ctx.strokeStyle='rgba(120,160,255,.10)';
    [30,50,70].forEach(l=>{
      ctx.beginPath(); ctx.moveTo(gut,RY(l)); ctx.lineTo(w-8,RY(l));
      ctx.setLineDash(l===50?[]:[3,3]); ctx.stroke(); ctx.setLineDash([]);
    });
    // zones de surachat / survente
    ctx.fillStyle='rgba(255,59,107,.06)'; ctx.fillRect(gut,RY(100),iw,RY(70)-RY(100));
    ctx.fillStyle='rgba(33,227,155,.06)'; ctx.fillRect(gut,RY(30),iw,RY(0)-RY(30));
    ctx.beginPath(); r.forEach((v,i)=> i?ctx.lineTo(Xc(i),RY(v)):ctx.moveTo(Xc(i),RY(v)));
    ctx.strokeStyle='#A97BFF'; ctx.lineWidth=1.4; ctx.stroke();
    ctx.fillStyle='rgba(169,123,255,.85)'; ctx.font='8px ui-monospace,monospace';
    ctx.fillText('RSI 14 · '+r[r.length-1].toFixed(0), gut+4, top+9);
  }

  // Prix moyen de la position
  if(X.pos){
    const y=Y(X.avg);
    ctx.setLineDash([6,4]); ctx.strokeStyle=X.pos>0?'#21E39B':'#FF3B6B'; ctx.lineWidth=1.2;
    ctx.beginPath(); ctx.moveTo(gut,y); ctx.lineTo(w-8,y); ctx.stroke(); ctx.setLineDash([]);
    ctx.fillStyle=X.pos>0?'#21E39B':'#FF3B6B'; ctx.fillRect(0,Math.round(y)-7,gut-2,14);
    ctx.fillStyle='#05070E'; ctx.font='600 9px ui-monospace,monospace';
    ctx.textAlign='right'; ctx.fillText(fmt(X.avg,2), gut-5, y); ctx.textAlign='left';
  }

  // Ordres en attente, dessinés sur le graphe
  X.orders.forEach(o=>{
    const y=Y(o.px);
    const col = o.kind==='stop'?'#FF3B6B':o.kind==='tp'?'#21E39B':'#22E0FF';
    ctx.setLineDash([2,4]); ctx.strokeStyle=col; ctx.lineWidth=1;
    ctx.beginPath(); ctx.moveTo(gut,y); ctx.lineTo(w-8,y); ctx.stroke(); ctx.setLineDash([]);
    ctx.fillStyle=col; ctx.font='700 8px ui-monospace,monospace'; ctx.textAlign='right';
    ctx.fillText(o.kind==='stop'?'STOP':o.kind==='tp'?'CIBLE':'LIMITE', w-12, y-4);
    ctx.textAlign='left';
  });

  // Dernier prix
  const yp=Y(X.px);
  const upNow = X.live ? X.px>=X.live.o : true;
  const pc = upNow?'#21E39B':'#FF3B6B';
  ctx.setLineDash([2,3]); ctx.strokeStyle=pc; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(gut,yp); ctx.lineTo(w-8,yp); ctx.stroke(); ctx.setLineDash([]);
  ctx.fillStyle=pc; ctx.fillRect(0,Math.round(yp)-8,gut-2,16);
  ctx.fillStyle='#05070E'; ctx.font='700 10px ui-monospace,monospace';
  ctx.textAlign='right'; ctx.textBaseline='middle';
  ctx.fillText(fmt(X.px,2), gut-5, yp);
  ctx.textAlign='left'; ctx.textBaseline='alphabetic';

  drawDrawings(ctx, w, h);

  // Croix de visée + prix sous le curseur
  if(X.mouse.in && X.tool==='cross'){
    ctx.setLineDash([3,3]); ctx.strokeStyle='rgba(232,239,255,.25)'; ctx.lineWidth=1;
    ctx.beginPath(); ctx.moveTo(gut,X.mouse.y); ctx.lineTo(w-8,X.mouse.y);
    ctx.moveTo(X.mouse.x,0); ctx.lineTo(X.mouse.x,priceH); ctx.stroke(); ctx.setLineDash([]);
    const pv = mx - (X.mouse.y-pad)/(priceH-pad*2)*rg;
    ctx.fillStyle='var(--slate)'; ctx.fillStyle='#131B2E';
    const my=Math.round(X.mouse.y);
    ctx.fillRect(0,my-7,gut-2,14);
    ctx.strokeStyle='rgba(120,220,255,.4)'; ctx.strokeRect(crisp(0,1),crisp(my-7,1),gut-2,14);
    ctx.fillStyle='#E8EFFF'; ctx.font='9px ui-monospace,monospace';
    ctx.textAlign='right'; ctx.textBaseline='middle';
    ctx.fillText(fmt(pv,2), gut-5, X.mouse.y);
    ctx.textAlign='left'; ctx.textBaseline='alphabetic';
  }

  // Bandeau : OHLC de la dernière bougie
  const lastC = view[view.length-1];
  $('#xPx').textContent = fmt(X.px,2);
  $('#xPx').style.color = pc;
  $('#xO').textContent=fmt(lastC.o,2); $('#xH').textContent=fmt(lastC.h,2);
  $('#xL').textContent=fmt(lastC.l,2); $('#xC').textContent=fmt(lastC.c,2);
  const ch=(X.px/view[0].c-1)*100;
  const ce=$('#xChg');
  ce.innerHTML = `<b style="color:${ch>=0?'var(--green)':'var(--red)'}">
    ${ch>=0?'+':''}${fmt(ch,2)}%</b>sur la vue`;
}

/* --- Outils de dessin : ancrés en (index de bougie, prix) --- */
function pxToData(mx,my){
  const g=X.geo; if(!g) return null;
  return {i:(mx-g.gut)/g.cw, p: g.mx - (my-g.pad)/(g.priceH-g.pad*2)*g.rg};
}
function dataToPx(d){
  const g=X.geo;
  return {x: g.gut + d.i*g.cw, y: g.pad + (g.mx-d.p)/g.rg*(g.priceH-g.pad*2)};
}

function drawDrawings(ctx,w,h){
  const all = X.drawing ? X.draws.concat([X.drawing]) : X.draws;
  all.forEach(d=>{
    const a=dataToPx(d.a), b=dataToPx(d.b);
    ctx.lineWidth=1.4; ctx.strokeStyle=d.col||'#22E0FF';
    if(d.t==='trend'){
      ctx.beginPath(); ctx.moveTo(a.x,a.y); ctx.lineTo(b.x,b.y); ctx.stroke();
      [a,b].forEach(p=>{ ctx.beginPath(); ctx.arc(p.x,p.y,3,0,7);
        ctx.fillStyle=d.col||'#22E0FF'; ctx.fill(); });
    }
    if(d.t==='hline'){
      ctx.setLineDash([]); ctx.beginPath();
      ctx.moveTo(X.geo.gut,a.y); ctx.lineTo(w-8,a.y); ctx.stroke();
      ctx.fillStyle=d.col||'#22E0FF'; ctx.font='8px ui-monospace,monospace';
      ctx.fillText(fmt(d.a.p,2), w-46, a.y-4);
    }
    if(d.t==='rect'){
      ctx.fillStyle='rgba(34,224,255,.08)';
      ctx.fillRect(a.x,a.y,b.x-a.x,b.y-a.y);
      ctx.strokeRect(a.x,a.y,b.x-a.x,b.y-a.y);
    }
    if(d.t==='fib'){
      // Niveaux de retracement classiques
      const L=[0,.236,.382,.5,.618,.786,1];
      L.forEach(l=>{
        const p = d.a.p + (d.b.p-d.a.p)*l;
        const y = dataToPx({i:0,p}).y;
        ctx.strokeStyle=`rgba(255,176,58,${l===0||l===1?.8:.4})`;
        ctx.beginPath(); ctx.moveTo(Math.min(a.x,b.x),y); ctx.lineTo(Math.max(a.x,b.x),y);
        ctx.stroke();
        ctx.fillStyle='rgba(255,176,58,.9)'; ctx.font='8px ui-monospace,monospace';
        ctx.fillText((l*100).toFixed(1)+'%  '+fmt(p,2), Math.max(a.x,b.x)+4, y-3);
      });
    }
    if(d.t==='measure'){
      const dp = d.b.p-d.a.p, pct = dp/d.a.p*100;
      const up = dp>=0;
      ctx.fillStyle = up?'rgba(33,227,155,.12)':'rgba(255,59,107,.12)';
      ctx.fillRect(a.x,a.y,b.x-a.x,b.y-a.y);
      ctx.strokeStyle = up?'#21E39B':'#FF3B6B';
      ctx.strokeRect(a.x,a.y,b.x-a.x,b.y-a.y);
      ctx.fillStyle = up?'#21E39B':'#FF3B6B'; ctx.font='700 9px ui-monospace,monospace';
      ctx.fillText(`${up?'+':''}${fmt(dp,2)} (${up?'+':''}${fmt(pct,2)}%) · ${Math.abs(Math.round(d.b.i-d.a.i))} bougies`,
        Math.min(a.x,b.x)+4, Math.min(a.y,b.y)-5);
    }
  });
}

/* --- Souris sur le graphique --- */
(function bindChartMouse(){
  const cv = $('#termChart');
  cv.addEventListener('mousemove', e=>{
    const r = cv.getBoundingClientRect();
    X.mouse.x = e.clientX-r.left; X.mouse.y = e.clientY-r.top; X.mouse.in = true;
    if(X.drawing){
      const d = pxToData(X.mouse.x, X.mouse.y);
      if(d) X.drawing.b = d;
    }
  });
  cv.addEventListener('mouseleave', ()=>X.mouse.in=false);
  cv.addEventListener('mousedown', e=>{
    if(X.tool==='cross') return;
    const r = cv.getBoundingClientRect();
    const d = pxToData(e.clientX-r.left, e.clientY-r.top);
    if(!d) return;
    const col = {trend:'#22E0FF',hline:'#A97BFF',rect:'#22E0FF',
                 fib:'#FFB03A',measure:'#21E39B'}[X.tool];
    X.drawing = {t:X.tool, a:d, b:d, col};
    Sound.play('click');
  });
  window.addEventListener('mouseup', ()=>{
    if(X.drawing){ X.draws.push(X.drawing); X.drawing=null; }
  });
})();

/* --- Contrôles --- */
$$('#xTf button').forEach(b=>b.onclick=()=>{
  X.tf=+b.dataset.tf; $$('#xTf button').forEach(x=>x.classList.toggle('on',x===b));
  X.draws=[];                       // les dessins sont ancrés à l'échelle : on repart propre
  Sound.play('click');
});
$$('#xType button').forEach(b=>b.onclick=()=>{
  X.type=b.dataset.ty; $$('#xType button').forEach(x=>x.classList.toggle('on',x===b));
  Sound.play('click');
});
$$('#xInd button').forEach(b=>b.onclick=()=>{
  X.ind[b.dataset.in]=!X.ind[b.dataset.in];
  b.classList.toggle('on', X.ind[b.dataset.in]); Sound.play('click');
});
$$('#xOType button').forEach(b=>b.onclick=()=>{
  $$('#xOType button').forEach(x=>x.classList.toggle('on',x===b));
  $('#xLimitWrap').style.display = b.dataset.ot==='limit'?'block':'none';
  Sound.play('click');
});
$$('#xTools .tool[data-tool]').forEach(b=>b.onclick=()=>{
  X.tool=b.dataset.tool;
  $$('#xTools .tool[data-tool]').forEach(x=>x.classList.toggle('on',x===b));
  $('#termChart').style.cursor = X.tool==='cross'?'crosshair':'copy';
  Sound.play('click');
});
$('#xClear').onclick = ()=>{ X.draws=[]; Sound.play('click'); toast('Dessins effacés.'); };
$('#xBuy').onclick = ()=>submit(1);
$('#xSell').onclick = ()=>submit(-1);
$('#xFlat').onclick = ()=>{
  if(!X.pos) return toast('Aucune position ouverte.');
  const r = matchMarket(-Math.sign(X.pos), Math.abs(X.pos));
  if(r) applyFill(-Math.sign(X.pos), r.filled, r.avgPx, 'clôture');
  X.orders = X.orders.filter(o=>o.kind==='limit');
  buildBook(); renderPad();
};
$('#xPlay').onclick = e => {
  X.playing=!X.playing; e.currentTarget.textContent = X.playing?'⏸':'▶'; Sound.play('click');
};
$('#xSpeed').onclick = e => {
  // Cadence : Lent (1800ms) → Normal (1200) → Rapide (500) → Très rapide (200)
  const steps = [1800, 1200, 500, 200];
  const labels = ['Lent', 'Normal', 'Rapide', 'Très rapide'];
  X._spd = ((X._spd??1)+1) % steps.length;
  X.interval = steps[X._spd];
  X.speed = 1;   // un seul pas par tick : le rythme vient de l'intervalle, pas du batch
  e.currentTarget.textContent = 'Vitesse : '+labels[X._spd]; Sound.play('click');
};
$('#xReset').onclick = ()=>{
  Object.assign(X,{cash:10000,pos:0,avg:0,realized:0,orders:[],fills:[],draws:[]});
  renderPad(); Sound.play('click'); toast('Compte remis à 10 000 €.');
};
// Backtest : jouer tout l'historique restant instantanément jusqu'au bilan
$('#xRunAll').onclick = ()=>{
  if(X.mode!=='backtest') return;
  X.playing = true;
  let guard = 0;
  // on continue tant qu'il reste des bougies ; xStep déclenchera le bilan au dernier pas
  while(X.mode==='backtest' && X.playing && guard++ < 5000){
    xStep();
    if(X.btIndex >= AAPL_DATA.length){ xStep(); break; }  // pas final -> showBacktestReport()
  }
  renderBook(); renderPad(); drawTerm();
};
['#xQty','#xSL','#xTP'].forEach(s=>$(s).addEventListener('input', renderPad));
$('#xUseSL').onchange = $('#xUseTP').onchange = ()=>{ attachExits(); renderPad(); };

/** Pré-remplit stop et cible autour du prix courant. */
function primeExits(){
  $('#xSL').value = (X.px*.99).toFixed(2);
  $('#xTP').value = (X.px*1.02).toFixed(2);
  $('#xLimit').value = X.px.toFixed(2);
}
primeExits(); renderBook(); renderPad();


/* Une seule requestAnimationFrame pour toute l'application.
   Chaque écran ne calcule QUE s'il est visible → fluide sur machine modeste. */

let last = 0, acc = 0;
function loop(t){
  const dt = t - last; last = t;
  acc += dt;

  // Logique de marché à ~2,5 Hz : on a le temps de LIRE avant que ça bouge.
  // Le rendu reste à 60 fps — c'est la logique qui ralentit, pas l'animation.
  // Rythme du marché : intervalle réglable (mode libre) — bien plus lent qu'avant.
  // xInterval est piloté par le bouton de vitesse. Défaut 1200 ms = posé.
  if(acc > (X.interval||1200)){
    acc = 0;
    if(screen===0) marketStep();
    if(screen===1) whyStep();
    if(screen===3) tradeStep();
    if(screen===6){ xStep(); renderBook(); renderPad(); }
  }

  // Rendu : uniquement l'écran visible
  switch(screen){
    case 0: drawMain(); drawWorld(); break;
    case 1: whyDraw(); break;
    case 2: drawSim(); break;
    case 3: drawTrade(); break;
    case 5: chStep(); drawCh(); break;
    case 6: drawTerm(); break;
  }
  tickCounters();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

// Premiers rendus — terminal
renderBook(); renderPad(); drawTerm();
toast('Terminal de trading. Le carnet est vivant, le slippage est réel.');
</script>
</body>
</html>
