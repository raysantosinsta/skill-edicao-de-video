---
name: motion-editorial-kinetic
description: Transforma um roteiro curto (com ou sem vídeo de apresentador) em vídeo vertical 9:16 de motion graphics "editorial kinetic" — alternando dinamicamente entre o apresentador em tela cheia (full-cam), tela dividida 50/50 (apresentador + motion simultâneos) e cenas de motion puro (claro creme com grid / escuro preto com glow), tipografia palavra por palavra com palavra-chave em vermelho, um objeto-herói por cena, cortes no beat e transições iris/ripple. Use quando o usuário pedir um vídeo de motion/reels/shorts nesse estilo, quiser mesclar vídeo de pessoa falando com motion graphics, ou mandar um roteiro/ideia e quiser o vídeo pronto em HTML + Canvas gravando .webm.
---

# Motion Editorial Kinetic (Híbrido: Apresentador + Motion)

Skill extraída de análise frame a frame (`720×1280`, `25 fps`, `15–20 s`, `10–11 cenas`) e expandida para suportar **montagem híbrida** — intercalando o vídeo do apresentador em **tela cheia**, **metade da tela com motion simultâneo** e **cenas de motion puro**. **Replique o sistema visual e o ritmo, não o conteúdo.**

---

## 1. Quando usar / entradas

- **Entrada mínima do usuário:** um roteiro (6–14 frases curtas) ou só o tema + opcionalmente o arquivo de vídeo do apresentador (`.mp4`, `.mov`, `.webm`). Se vier só o tema, escreva o roteiro usando a estrutura da seção 3.
- **Para cada frase/cena, marque:**
  - `{palavra}` = palavra-chave (vira vermelha, grande, extrabold). Uma por frase, no máximo duas.
  - **Modo de enquadramento (`layout`):**
    - `full-cam` = Apresentador em **tela cheia** (`720×1280`), com ou sem legenda cinética minimalista na zona segura inferior.
    - `split` = **Tela dividida 50/50** (`720×640` vídeo do apresentador + `720×640` motion editorial kinetic simultâneos).
    - `motion` = **Apenas motion** em tela cheia (`720×1280`), sem câmera.
  - **Tipo de fundo (para `motion` e metade motion do `split`):** `claro` ou `escuro`.
  - **Objeto-herói (para `motion` e `split`):** (ex.: lâmpada, maleta de dinheiro, teclado, nota fixada, emoji, mockup de perfil, logo).
- **Entrega:** um único arquivo `.html` (Canvas `720×1280`, `requestAnimationFrame`, seletor `<input type="file" accept="video/*">` para carregar o vídeo do apresentador com fallback visual automático, e botão "Gravar .webm" usando `MediaRecorder` em `canvas.captureStream(25)` + áudio do vídeo). Sem dependências externas.

---

## 2. Especificações técnicas

| Item | Valor |
| :--- | :--- |
| **Formato** | 9:16, 720×1280 (renderizar em 1080×1920 se o usuário pedir HD) |
| **FPS** | 25 |
| **Duração** | 15–20 s (ideal ~18 s) |
| **Cenas** | 10–11, entre 0,75 s e 3,2 s (média ≈ 1,6 s) |
| **Modos de Layout** | `full-cam` (100% vídeo) · `split` (50% vídeo + 50% motion) · `motion` (100% motion) |
| **Cortes medidos** | `1,44 · 3,2 · 4,88 · 5,96 · 7,48 · 9,56 · 12,76 · 14,16 · 15,56 · 16,32 s` |
| **Ritmo da fala** | ≈ 2,5–3 palavras/s; cada palavra aparece sincronizada com a fala do vídeo/locução |
| **Áudio** | Fala contínua do vídeo + SFX (whoosh/impact) em cada corte; picos fortes em `4,8 · 7,5 · 9,0 · 12,7 · 15,8 s` |

---

## 3. Estrutura narrativa e dinâmica de enquadramento

Uma ideia por cena. Alterne **presença humana** (`full-cam`), **explicação visual acompanhada** (`split`) e **impacto gráfico puro** (`motion`):

- **`full-cam` (Tela cheia):** use na abertura/gancho (conexão ocular imediata), em frases de autoridade pessoal e no CTA final.
- **`split` (Metade vídeo + Metade motion):** use quando o apresentador explica um conceito, compara ideias ou lista pontos — o rosto mantém retenção enquanto o motion ilustra a palavra-chave ao vivo.
- **`motion` (Apenas motion):** use em viradas bruscas, metáforas visuais fortes, punchlines e telas de tese pura para quebrar o padrão visual.

| # | Tempo | Layout | Fundo Motion | Função | Exemplo no original | Objeto-herói |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | 0–1,4 | `full-cam` | — | Gancho humano (promessa) | *"You've got the ideas and content"* | Legenda cinética sutil na base |
| **2** | 1,4–3,2 | `split` (top cam) | escuro | Virada/dor ilustrada | *"But your growth? … still stuck"* | Figura em halftone com cabeça = círculo de texto |
| **3** | 3,2–4,9 | `motion` | escuro | Tese (só tipografia) | *"Because content without an audience"* | Nenhum — texto puro com glow |
| **4** | 4,9–6,0 | `motion` | claro | Desprezo (quebra rápida) | *"is just noise"* | Emoji palhaço + fita cinza curva |
| **5** | 6,0–7,5 | `split` (top cam) | escuro | Reframe de valor | *"And the audience is the real money"* | Maleta de dinheiro girando em 3D |
| **6** | 7,5–9,6 | `motion` | claro | Lista de 3 perdas | *"Value: No eyeballs / No impact / No earnings"* | Nota fixada com alfinete vermelho |
| **7** | 9,6–12,8 | `split` (bottom cam) | claro | Mito vs. verdade | *"Instagram doesn't reward effort. It rewards strategy"* | Logo da plataforma + ripple de toque |
| **8** | 12,8–14,2 | `motion` | escuro | Prova visual | *Mockup do perfil com números* | Cartão de perfil flutuando |
| **9** | 14,2–15,6 | `split` (top cam) | claro | Empatia | *"Your content's working hard"* | Teclado inclinado, cortado no canto, com fita |
| **10** | 15,6–16,3 | `motion` | claro | Punchline | *"But not smart"* | Emoji óculos + dedo apontando |
| **11** | 16,3–17,9 | `full-cam` | — | CTA direto | *"Hit the DM button to fix that"* | Legenda cinética com destaque vermelho |

> **Regras de ritmo:**
> 1. Nunca use mais de 2 cenas seguidas do mesmo fundo (`claro`/`escuro`) nas áreas de motion.
> 2. Nunca deixe o apresentador em `full-cam` por mais de `3,5 s` sem cortar para `split` ou `motion`.
> 3. No modo `split`, varie ocasionalmente entre `camPos: 'top'` (padrão) e `camPos: 'bottom'` para dinamismo.

---

## 4. Sistema visual e regras por modo de enquadramento

### Paleta
- **Claro:** fundo `#FAF6EE` (creme) + grão de papel sutil (ruído 3–4 % opacidade); texto conectivo `#111`.
- **Escuro:** `#000` puro com vinheta; texto conectivo `#FFF`.
- **Destaque:** vermelho `#E10F14` (glow `rgba(255,20,20,.8)`). É a única cor de ênfase.
- **Cinza-fita:** `#BDB8B0`. **Cinza-objeto:** `#8E8E8E` (nota), sombras `rgba(0,0,0,.25)`.

### Regras espaciais por `layout`
1. **Modo `motion` (Tela cheia `720×1280`):**
   - Grid fino (`48 px`, `rgba(0,0,0,.07)` no claro / `rgba(255,255,255,.08)` no escuro), fita curva grossa (`stroke ≈ 90 px`), barcode/selo `"HD"`, objeto-herói fora do centro com sombra (`blur 30 px`, `25 %`) e push-in (`scale 1,00 → 1,08`).
2. **Modo `split` (Metade vídeo `720×640` + Metade motion `720×640`):**
   - **Recorte do vídeo:** aplicar crop tipo `cover` mantendo o rosto/ombros centralizados (`focusY ≈ 0.28`) para não cortar a cabeça do apresentador no quadro `9:8`.
   - **Área do motion:** isolada com `ctx.clip()` na metade oposta (`0..640` ou `640..1280`), mantendo o grid, fita curva reduzida (`stroke ≈ 55 px`) e objeto-herói proporcional (`scale ≈ 0.72` do tamanho full) encostado na borda lateral para deixar espaço livre à tipografia.
   - **Divisão:** linha divisória limpa de `3–4 px` (`rgba(0,0,0,.15)` no claro ou `rgba(255,255,255,.18)` no escuro) separando vídeo e motion.
3. **Modo `full-cam` (Apresentador tela cheia `720×1280`):**
   - Vídeo ocupa `100 %` do quadro (`focusY ≈ 0.32`).
   - **Sem objetos-heróis** sobre o rosto do apresentador.
   - Se usar legenda cinética (`showCaption: true`), aplicar gradiente escuro suave apenas no terço inferior (`y: 0.62 H → H`) e posicionar o texto na zona segura (`cy = 0.78 H`, acima dos botões de Reels/Shorts/TikTok).

---

## 5. Tipografia cinética (adaptada aos 3 modos)

- **Fonte:** grotesca neo-realista — `Inter, "Helvetica Neue", Arial, sans-serif`.
- **Escala por modo:**
  - `motion` (tela cheia): base `S = 60 px`, palavra-chave `1,9 × S` (`~114 px`), peso `800`, tracking `-0.04em`.
  - `split` (metade da tela): base `S = 44 px`, palavra-chave `1,75 × S` (`~77 px`), garantindo margem lateral mínima de `40 px`.
  - `full-cam` (legenda na base): base `S = 46 px`, palavra-chave `1,45 × S` (`~67 px`), máximo 2 linhas curtas para não poluir o quadro.
- **Conectivas:** peso `500`, cor `#111` (fundo claro) ou `#FFF` (fundo escuro / `full-cam`).
- **Entrada palavra por palavra** (`150–220 ms` cada), sincronizada com a fala:
  - `opacity 0→1`, `blur 8px→0`, `translateY 14px→0`, `scale .85→1`.
  - Palavra-chave usa overshoot (`easeOutBack`).
- **Texto ligado ao objeto:** em `motion` e `split`, posicione o texto encostando no herói (acima/ao lado).
- **Sem sobreposição (regra obrigatória):** a palavra-chave vermelha (`key: true`) **deve existir**, mas **nunca pode sobrescrever ou colidir** com as palavras conectivas da mesma linha ou de linhas adjacentes. Calcule a altura de cada linha pela maior fonte daquela linha (`max(s) * 1.08`) usando `textBaseline = 'middle'` (centralizando o bloco pela soma real das alturas) e aplique redução proporcional automática (`fitScale`) se a largura da linha exceder `W - 80`.
- **Fim de cena:** corte seco junto com a cena (sem fade-out lento).

---

## 6. Transições (somente estas)

1. **Corte seco no beat + SFX whoosh/impact:** padrão para `~70 %` das trocas (inclusive entre `full-cam`, `split` e `motion`).
2. **Zoom-blur com dessaturação:** último `0,2 s` antes de um corte dramático — cena escala `1,0 → 1,3` com blur e corta para preto.
3. **Íris circular (máscara):** círculo preto abre/fecha a partir do centro (`Raio = progresso × hypot(W,H)/2`, `≈ 0,3 s`, `easeInOut`) — ótimo para entrar/sair de `full-cam` ou cenas escuras.
4. **Ripple de toque:** círculo rosado (`rgba(255,120,120,.35)` + anel `#FF7B7B`) cresce a partir de um clique sobre o herói (`≈ 0,5 s`).
5. **Lavagem para branco** (`0,25 s`) antes de uma revelação importante.
6. **Zoom-in na nota/objeto:** push-in progressivo (`~1,8×`) ao completar uma lista no modo `motion` ou `split`.

> **Proibido:** crossfade longo, wipe lateral lento, glitch, shake de câmera.

---

## 7. Áudio e sincronização com o vídeo do apresentador

- **Master Clock:** o `<video>` do apresentador guia o tempo `T = srcVid.currentTime` durante a reprodução e exportação (se não houver vídeo carregado, usa o relógio `performance.now()`).
- **Mixagem na gravação:** ao clicar em **Gravar .webm**, capturar o stream visual do Canvas (`cv.captureStream(FPS)`) e combinar com a trilha de áudio do `<video>` (`srcVid.captureStream().getAudioTracks()`) no mesmo `MediaRecorder`, entregando o `.webm` já com voz + vídeo + motion sincronizados.
- **SFX:** listar ao final os timestamps exatos de corte (`whoosh`, `click`, `tap`, `impact`) para reforço sonoro na edição final.

---

## 8. Implementação (esqueleto obrigatório)

```html
<div style="display:flex;gap:12px;align-items:center;margin-bottom:10px;font-family:sans-serif">
  <input type="file" id="vidIn" accept="video/*">
  <button id="playBtn">Play / Pause</button>
  <button id="rec">Gravar .webm</button>
</div>
<canvas id="c" width="720" height="1280" style="max-height:85vh;background:#000"></canvas>
<video id="v" playsinline crossorigin="anonymous" style="display:none"></video>

<script>
const W=720,H=1280,FPS=25,RED='#E10F14',CREAM='#FAF6EE';
const cv=document.getElementById('c'),ctx=cv.getContext('2d'),vid=document.getElementById('v');
const clamp=(x,a=0,b=1)=>Math.min(b,Math.max(a,x));
const prog=(t,s,d)=>clamp((t-s)/d);
const ease={
  out:t=>1-Math.pow(1-t,3),
  back:t=>{const c=1.70158;return 1+(c+1)*Math.pow(t-1,3)+c*Math.pow(t-1,2)},
  io:t=>t<.5?4*t*t*t:1-Math.pow(-2*t+2,3)/2
};

// fundos adaptáveis a tela cheia (H) ou meia tela (H/2)
function bgLight(t,h=H){ctx.fillStyle=CREAM;ctx.fillRect(0,0,W,h);grid('rgba(0,0,0,.07)',h);}
function bgDark(t,h=H){ctx.fillStyle='#000';ctx.fillRect(0,0,W,h);grid('rgba(255,255,255,.08)',h);
  const g=ctx.createRadialGradient(W/2,h/2,h*.22,W/2,h/2,h*.7);
  g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(1,'rgba(0,0,0,.85)');ctx.fillStyle=g;ctx.fillRect(0,0,W,h);}
function grid(c,h=H){ctx.strokeStyle=c;ctx.lineWidth=1;ctx.beginPath();
  for(let x=0;x<W;x+=48){ctx.moveTo(x,0);ctx.lineTo(x,h)}
  for(let y=0;y<h;y+=48){ctx.moveTo(0,y);ctx.lineTo(W,y)}ctx.stroke();}
function ribbon(cx,cy,r,a0,a1,w=90){ctx.save();ctx.strokeStyle='#BDB8B0';ctx.lineWidth=w;
  ctx.beginPath();ctx.arc(cx,cy,r,a0,a1);ctx.stroke();ctx.restore();}

// recorte inteligente do apresentador (tela cheia 720x1280 ou metade 720x640)
function drawVideoCover(dx,dy,dw,dh,focusY=.3){
  ctx.save();ctx.beginPath();ctx.rect(dx,dy,dw,dh);ctx.clip();
  if(vid.readyState>=2&&vid.videoWidth>0){
    const vw=vid.videoWidth,vh=vid.videoHeight,sc=Math.max(dw/vw,dh/vh);
    const sw=dw/sc,sh=dh/sc,sx=(vw-sw)*.5,sy=clamp((vh-sh)*focusY,0,Math.max(0,vh-sh));
    ctx.drawImage(vid,sx,sy,sw,sh,dx,dy,dw,dh);
  }else{
    // placeholder de preview quando nenhum vídeo foi anexado ainda
    const g=ctx.createLinearGradient(dx,dy,dx,dy+dh);g.addColorStop(0,'#232730');g.addColorStop(1,'#0e1014');
    ctx.fillStyle=g;ctx.fillRect(dx,dy,dw,dh);
    ctx.fillStyle='rgba(255,255,255,.12)';
    ctx.beginPath();ctx.arc(dx+dw/2,dy+dh*.36,Math.min(dw,dh)*.14,0,7);ctx.fill();
    ctx.beginPath();ctx.arc(dx+dw/2,dy+dh*.76,Math.min(dw,dh)*.27,Math.PI,0);ctx.fill();
    ctx.fillStyle='rgba(255,255,255,.55)';ctx.font='500 20px Inter,sans-serif';ctx.textAlign='center';
    ctx.fillText('Vídeo do apresentador',dx+dw/2,dy+dh*.9);
  }
  ctx.restore();
}

// texto cinético: lines = [[{w:'You’ve',at:0},{w:'got',at:.12}],[{w:'ideas',at:.5,key:true}]]
function kText(lines,{t,cx=W/2,cy=H/2,size=60,keyMult=1.9,dark=false,tilt=0,maxW=W-80}){
  ctx.save();ctx.translate(cx,cy);ctx.rotate(tilt*Math.PI/180);ctx.textBaseline='middle';
  const measured=lines.map(line=>{
    const it=line.map(o=>{const s=o.key?size*keyMult:size;
      ctx.font=`${o.key?800:500} ${s}px Inter,"Helvetica Neue",Arial,sans-serif`;
      ctx.letterSpacing=o.key?'-0.04em':'-0.02em';
      return {...o,s,wd:ctx.measureText(o.w).width}});
    const gap=size*.26,rawTotal=it.reduce((a,i)=>a+i.wd,0)+gap*(it.length-1);
    const fit=rawTotal>maxW?maxW/rawTotal:1;
    const lineH=Math.max(...it.map(i=>i.s))*fit*1.08;
    return {it,gap:gap*fit,total:rawTotal*fit,fit,lineH};
  });
  let y=-measured.reduce((a,l)=>a+l.lineH,0)/2;
  for(const l of measured){
    let x=-l.total/2;const cyLine=y+l.lineH/2;
    for(const i of l.it){
      const wd=i.wd*l.fit,s=i.s*l.fit,p=prog(t,i.at,.2);
      if(p>0){const e=i.key?ease.back(p):ease.out(p);
        ctx.save();ctx.globalAlpha=ease.out(p);ctx.filter=`blur(${(1-p)*8}px)`;
        ctx.translate(x+wd/2,cyLine+(1-e)*14);ctx.scale(.85+.15*e,.85+.15*e);
        ctx.font=`${i.key?800:500} ${s}px Inter,"Helvetica Neue",Arial,sans-serif`;
        ctx.letterSpacing=i.key?'-0.04em':'-0.02em';ctx.textAlign='center';
        const col=i.key?RED:(dark?'#fff':'#111');
        if(dark){ctx.shadowColor=i.key?'rgba(255,20,20,.85)':'rgba(0,0,0,.7)';ctx.shadowBlur=i.key?28:14;}
        ctx.fillStyle=col;ctx.fillText(i.w,0,0);ctx.restore();}
      x+=wd+l.gap;}
    y+=l.lineH;}
  ctx.restore();}

// helpers dos 3 modos de layout
function renderFullCam({t,lines,showCaption=true}){
  drawVideoCover(0,0,W,H,.32);
  if(showCaption&&lines){
    const g=ctx.createLinearGradient(0,H*.62,0,H);
    g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(1,'rgba(0,0,0,.7)');
    ctx.fillStyle=g;ctx.fillRect(0,H*.62,W,H*.38);
    kText(lines,{t,cx:W/2,cy:H*.78,size:46,keyMult:1.45,dark:true});
  }
}

function renderSplit({t,camPos='top',dark=false,drawHero,lines,tilt=0}){
  const half=H/2,camY=camPos==='top'?0:half,motY=camPos==='top'?half:0;
  drawVideoCover(0,camY,W,half,.28);
  ctx.save();ctx.beginPath();ctx.rect(0,motY,W,half);ctx.clip();ctx.translate(0,motY);
  if(dark)bgDark(t,half);else bgLight(t,half);
  if(drawHero)drawHero(t,W,half);
  if(lines)kText(lines,{t,cx:W/2,cy:half*.54,size:44,keyMult:1.75,dark,tilt});
  ctx.restore();
  ctx.fillStyle=dark?'rgba(255,255,255,.2)':'rgba(0,0,0,.16)';
  ctx.fillRect(0,half-2,W,4);
}

// transições
function irisIn(t,s,d,drawScene){const R=ease.io(prog(t,s,d))*Math.hypot(W,H)/2;
  ctx.save();ctx.beginPath();ctx.arc(W/2,H/2,R,0,7);ctx.clip();drawScene();ctx.restore();}
function ripple(t,s,x,y){const p=prog(t,s,.5);if(!p)return;const R=ease.out(p)*Math.hypot(W,H);
  ctx.save();ctx.fillStyle='rgba(255,120,120,.35)';ctx.strokeStyle='#FF7B7B';ctx.lineWidth=8;
  ctx.beginPath();ctx.arc(x,y,20+R,0,7);ctx.fill();ctx.stroke();ctx.restore();}

// cenas: alternando full-cam, split (vídeo + motion) e motion puro
const scenes=[
  {s:0,    e:1.44, draw:t=>renderFullCam({t,lines:[[{w:'Você tem',at:0}],[{w:'boas',at:.3},{w:'IDEIAS',at:.5,key:true}]]})},
  {s:1.44, e:3.20, draw:t=>renderSplit({t,camPos:'top',dark:true,drawHero:(t,w,h)=>{/* herói 640px */},lines:[[{w:'Mas seu perfil',at:0}],[{w:'está',at:.4},{w:'TRAVADO',at:.6,key:true}]]})},
  {s:3.20, e:4.88, draw:t=>{bgDark(t);kText([[{w:'Conteúdo sem',at:0}],[{w:'AUDIÊNCIA',at:.45,key:true}]],{t,dark:true});}},
  {s:4.88, e:5.96, draw:t=>{bgLight(t);ribbon(120,640,420,-.6,.7);kText([[{w:'é só',at:0}],[{w:'BARULHO',at:.3,key:true}]],{t,tilt:-6});}},
  // ... continuar alternando full-cam, split e motion até ~18 s
];

let t0=null,playing=true;
function frame(T){const sc=scenes.find(s=>T>=s.s&&T<s.e)||scenes.at(-1);
  ctx.clearRect(0,0,W,H);sc.draw(T-sc.s);}
function loop(n){
  if(vid.readyState>=2&&!vid.paused){frame(vid.currentTime);}
  else if(playing){t0??=n;const T=((n-t0)/1000)%scenes.at(-1).e;frame(T);}
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);

document.getElementById('vidIn').onchange=e=>{const f=e.target.files[0];if(f){vid.src=URL.createObjectURL(f);vid.play();}};
document.getElementById('playBtn').onclick=()=>{if(vid.src){vid.paused?vid.play():vid.pause();}else{playing=!playing;}};

// gravação combinando Canvas + áudio do vídeo
document.getElementById('rec').onclick=()=>{
  const st=cv.captureStream(FPS);
  if(vid.src&&vid.captureStream){vid.captureStream().getAudioTracks().forEach(tr=>st.addTrack(tr));}
  const mr=new MediaRecorder(st,{mimeType:'video/webm;codecs=vp9',videoBitsPerSecond:8e6}),ch=[];
  mr.ondataavailable=e=>ch.push(e.data);
  mr.onstop=()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob(ch,{type:'video/webm'}));a.download='motion-hibrido.webm';a.click()};
  if(vid.src){vid.currentTime=0;vid.play();}else{t0=performance.now();}
  mr.start();setTimeout(()=>{mr.stop();if(vid.src)vid.pause();},(scenes.at(-1).e+.2)*1000);
};
</script>
```

> **Nota de implementação:**
> - Em cenas `full-cam`, use `renderFullCam` (evite desenhar objetos-heróis sobre o rosto).
> - Em cenas `split`, use `renderSplit` — a função já aplica `ctx.clip()` na metade de `640 px` e ajusta o tamanho da fonte automaticamente.
> - Em cenas `motion`, desenhe em tela cheia (`720×1280`) com `bgLight`/`bgDark`, decoração, objeto-herói e `kText`.

---

## 9. Procedimento

1. **Receber roteiro/tema (e vídeo, se houver):** dividir em 10–11 cenas de `0,75–3,2 s` seguindo a tabela da seção 3.
2. **Mapear cenas e enquadramentos:** definir para cada cena o `layout` (`full-cam`, `split` ou `motion`), palavras-chave `{vermelhas}`, fundo (`claro`/`escuro`) e herói; mostrar esse mapa ao usuário em 1 tabela curta.
3. **Sincronizar:** calcular `at` de cada palavra (`≈ 0,35–0,4 s` por palavra) alinhado à fala do apresentador.
4. **Codificar:** gerar o HTML único com o esqueleto da seção 8 (incluindo o uploader de vídeo e o gravador `.webm` com áudio).
5. **Entregar:** fornecer o arquivo `.html` + lista de timestamps de cortes para SFX (`whoosh`, `click`, `tap`, `impact`).

---

## 10. Checklist de qualidade

- [ ] Alternância equilibrada entre `full-cam`, `split` (50/50 vídeo + motion) e `motion` puro.
- [ ] Fundo de motion alterna `claro`/`escuro`; CTA final em `full-cam` ou `motion` escuro.
- [ ] Enquadramento do vídeo preserva rosto e ombros (`focusY ≈ 0.28–0.32`) sem cortar a cabeça no modo `split`.
- [ ] Legendas em `full-cam` ficam na zona segura (`cy ≈ 0.78 H`) sem cobrir o rosto.
- [ ] Toda frase tem 1 palavra-chave vermelha (`#E10F14`) maior que as demais, entrando palavra por palavra (`blur → nítido`), **sem sobrescrever ou colidir** com os outros textos da mesma linha ou de linhas vizinhas.
- [ ] Cenas `motion` e `split` têm objeto-herói com sombra, rotação e push-in + grid/fita.
- [ ] Pelo menos: 1 íris, 1 ripple/lavagem, 1 zoom-blur, demais cortes secos no beat.
- [ ] Duração total `15–20 s`, `25 fps`, `720×1280`, exportando `.webm` com áudio.

---

## 11. Erros a evitar

- **Poluição sobre o rosto:** colocar objetos-heróis ou textos gigantes no centro da tela durante cenas `full-cam`.
- **Cabeça cortada no `split`:** desenhar o vídeo sem `focusY` ajustado na metade de `720×640` (corta a testa ou o queixo do apresentador).
- **Estático demais:** deixar `full-cam` por mais de `3,5 s` seguidos sem cortar para `split` ou `motion`.
- **Texto estourando ou colidindo:** usar fonte `60 px` dentro do `split` de `640 px` de altura (use `42–46 px` no `split`) ou avançar `y` com `size` fixo/menor que a palavra-chave vermelha, fazendo o texto vermelho sobrescrever a linha anterior. Sempre calcule `lineH` pela maior fonte da linha (`max(s) * 1.08`) com `textBaseline = 'middle'`.
- **Cores:** usar 2+ cores de destaque (apenas vermelho `#E10F14`).
- **Timing:** animações lentas (`> 0,4 s` por entrada) ou crossfades longos — o estilo exige cortes secos no beat.