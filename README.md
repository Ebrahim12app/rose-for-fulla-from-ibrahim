<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>وردة من إبراهيم إلى فُلَّة</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }
        body {
            min-height: 100vh;
            background: radial-gradient(circle at 30% 20%, #faf0e2, #f3dfc9);
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Tahoma', 'Amiri', 'Traditional Arabic', serif;
            padding: 1rem;
        }
        .card {
            background: rgba(255, 245, 235, 0.94);
            backdrop-filter: blur(3px);
            border-radius: 3rem;
            box-shadow: 0 30px 45px rgba(70, 30, 5, 0.3);
            padding: 2rem 1.5rem;
            max-width: 900px;
            width: 100%;
            text-align: center;
            transition: 0.3s;
            border: 1px solid rgba(230, 180, 120, 0.5);
        }
        .poem-container {
            margin-bottom: 2rem;
            padding: 1rem;
            background: rgba(255, 245, 235, 0.7);
            border-radius: 2rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        .arabic-poem {
            font-size: 1.8rem;
            font-weight: 600;
            line-height: 2.5rem;
            color: #9b3a2a;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.05);
            font-family: 'Amiri', 'Traditional Arabic', serif;
            letter-spacing: 0.5px;
        }
        .arabic-poem p {
            margin: 0.5rem 0;
        }
        .btn-rose {
            background: radial-gradient(circle at 30% 20%, #db2c3b, #9a1e2a);
            border: none;
            color: white;
            font-size: 1.8rem;
            font-weight: bold;
            padding: 0.8rem 2rem;
            border-radius: 70px;
            cursor: pointer;
            box-shadow: 0 15px 25px rgba(140, 30, 20, 0.5);
            transition: transform 0.2s, box-shadow 0.2s;
            font-family: inherit;
            letter-spacing: 2px;
            margin: 0.5rem 0 1rem;
        }
        .btn-rose:hover {
            transform: translateY(-4px);
            box-shadow: 0 22px 32px rgba(140, 30, 20, 0.6);
        }
        .btn-rose:active { transform: translateY(2px); }
        
        .animation-container {
            display: none;
            animation: fadeInUp 0.6s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .canvas-wrapper {
            background: #2a221c;
            border-radius: 36px;
            padding: 12px;
            box-shadow: inset 0 0 0 2px #efcd9b, 0 25px 35px rgba(0,0,0,0.25);
        }
        canvas {
            display: block;
            width: 100%;
            height: auto;
            background: #fff7ef;
            border-radius: 28px;
            margin: 0 auto;
            box-shadow: 0 6px 14px rgba(0,0,0,0.1);
        }
        .dedication {
            margin-top: 1.5rem;
            font-size: 1.6rem;
            font-weight: bold;
            color: #b35238;
            font-family: 'Amiri', serif;
            background: rgba(255,235,210,0.6);
            display: inline-block;
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            letter-spacing: 1px;
        }
        .sub-message {
            font-size: 0.9rem;
            color: #b36b42;
            margin-top: 0.3rem;
            font-style: italic;
        }
        footer {
            margin-top: 1rem;
            font-size: 0.7rem;
            color: #c48255;
        }
        @media (max-width: 600px) {
            .arabic-poem { font-size: 1.3rem; line-height: 2rem; }
            .btn-rose { font-size: 1.3rem; padding: 0.6rem 1.5rem; }
            .dedication { font-size: 1.2rem; }
        }
    </style>
</head>
<body>
<div class="card">
    <!-- Poem + Button Section (initial visible) -->
    <div id="startPanel">
        <div class="poem-container">
            <div class="arabic-poem">
                <p>يا من على وجناتها تتفتح الورود</p>
                <p>حسنكِ نورٌ والجمال بكِ يزيد</p>
            </div>
        </div>
        <button id="magicButton" class="btn-rose">🌹 اضغط هنا 🌹</button>
        <div class="sub-message">✨ لتشاهدي وردة تنمو لأجلكِ ✨</div>
    </div>

    <!-- Rose Animation Panel (hidden initially) -->
    <div id="animationPanel" class="animation-container">
        <div class="canvas-wrapper">
            <canvas id="roseCanvas" width="800" height="560" style="width:100%; height:auto; max-width:800px; aspect-ratio:800/560"></canvas>
        </div>
        <div class="dedication">🌸 من إبراهيم إلى فُلَّة 🌸</div>
        <div class="sub-message">❤️ كل بتلة وكل شوكة نابضة بالحب ❤️</div>
        <footer>نمت هذه الوردة من جذور صغيرة لتزهر كجمالكِ</footer>
    </div>
</div>

<script>
    (function(){
        const startPanel = document.getElementById('startPanel');
        const animationPanel = document.getElementById('animationPanel');
        const magicBtn = document.getElementById('magicButton');
        const canvas = document.getElementById('roseCanvas');
        const ctx = canvas.getContext('2d');
        
        canvas.width = 800;
        canvas.height = 560;
        const W = 800, H = 560;
        
        let animFrame = null;
        let animStart = null;
        const GROW_DURATION = 8500; // 8.5 seconds
        let isAnimating = false;
        
        // ---- realistic soil ----
        function drawSoil(groundY) {
            ctx.fillStyle = '#3f2a1a';
            ctx.fillRect(0, groundY-6, W, 12);
            ctx.fillStyle = '#5d3e24';
            ctx.fillRect(0, groundY-3, W, 8);
            for(let i=0;i<100;i++){
                let x = Math.random() * W;
                let y = groundY - 3 + Math.random() * 8;
                ctx.fillStyle = `rgba(80, 50, 25, ${0.3+Math.random()*0.5})`;
                ctx.fillRect(x, y, 1.5, 1.5);
            }
            for(let i=0;i<40;i++){
                let gx = 8 + i*20 + Math.sin(i)*5;
                ctx.beginPath();
                ctx.moveTo(gx, groundY-4);
                ctx.lineTo(gx-5, groundY-16);
                ctx.lineTo(gx+2, groundY-20);
                ctx.fillStyle = `#5e8b3e`;
                ctx.fill();
            }
        }
        
        // ---- organic curved stem ----
        function drawStem(baseX, groundY, height, prog, sway) {
            if(height < 2) return;
            const tipY = groundY - height;
            const cp1x = baseX + sway * 0.4 + Math.sin(prog * Math.PI) * 3;
            const cp1y = groundY - height * 0.35;
            const cp2x = baseX + sway * 0.9 + Math.cos(prog * 1.2) * 2;
            const cp2y = groundY - height * 0.7;
            ctx.beginPath();
            ctx.moveTo(baseX, groundY);
            ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, baseX + sway, tipY);
            ctx.lineWidth = 3.8 + Math.min(3.5, prog * 3);
            ctx.strokeStyle = '#2d6b30';
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(baseX-1, groundY);
            ctx.bezierCurveTo(cp1x-1, cp1y, cp2x-1, cp2y, baseX+sway-1, tipY);
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = '#5fa54b';
            ctx.stroke();
            return { tipX: baseX + sway, tipY };
        }
        
        // ---- thorns ----
        function drawThorns(baseX, groundY, height, prog, sway) {
            if(prog < 0.28) return;
            for(let i=1; i<=6; i++){
                let t = i / 6.2;
                let y = groundY - height * t;
                let x = baseX + sway * t;
                if(y > groundY-height+12 && y < groundY-8){
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x + (i%2===0? -11:11), y-5);
                    ctx.lineTo(x + (i%2===0? -4:4), y+1);
                    ctx.fillStyle = '#7c5a38';
                    ctx.fill();
                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.lineTo(x + (i%2===0? -7:7), y-3);
                    ctx.lineTo(x, y-2);
                    ctx.fillStyle = '#b87c48';
                    ctx.fill();
                }
            }
        }
        
        // ---- realistic leaf with veins ----
        function drawLeaf(x, y, angle, size, side) {
            ctx.save();
            ctx.translate(x, y);
            ctx.rotate(angle * Math.PI/180);
            const w = 14 * size;
            const h = 28 * size;
            ctx.beginPath();
            ctx.ellipse(0, 0, w, h, 0, 0, Math.PI*2);
            const grad = ctx.createLinearGradient(-4, -4, 6, 6);
            grad.addColorStop(0, '#5f9e4a');
            grad.addColorStop(1, '#397a2a');
            ctx.fillStyle = grad;
            ctx.fill();
            ctx.shadowBlur = 2;
            ctx.shadowColor = 'rgba(0,0,0,0.2)';
            ctx.beginPath();
            ctx.moveTo(0,0);
            ctx.lineTo(0, -h*0.85);
            ctx.lineWidth = 1.8;
            ctx.strokeStyle = '#2c6420';
            ctx.stroke();
            for(let v=-1; v<=1; v+=2){
                ctx.beginPath();
                ctx.moveTo(0, -h*0.4);
                ctx.lineTo(v*w*0.6, -h*0.75);
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(0, -h*0.65);
                ctx.lineTo(v*w*0.35, -h*0.9);
                ctx.stroke();
            }
            ctx.shadowBlur = 0;
            ctx.restore();
        }
        
        function addLeaves(baseX, groundY, height, prog, sway) {
            if(prog < 0.22) return;
            let maturity = Math.min(1, (prog-0.22)/0.5);
            if(maturity <= 0) return;
            const t1 = 0.32;
            let y1 = groundY - height * t1;
            let x1 = baseX + sway * t1;
            drawLeaf(x1-3, y1, -42, maturity, 'left');
            const t2 = 0.62;
            let y2 = groundY - height * t2;
            let x2 = baseX + sway * t2;
            drawLeaf(x2+4, y2, 38, maturity, 'right');
            if(prog > 0.7){
                const t3 = 0.85;
                let y3 = groundY - height * t3;
                let x3 = baseX + sway * t3;
                drawLeaf(x3+2, y3, 18, maturity*0.85, 'top');
            }
        }
        
        // ---- hyper‑realistic rose with dewdrops ----
        function drawRose(cx, cy, bloom, rot) {
            if(bloom <= 0.01) return;
            ctx.save();
            ctx.shadowBlur = 8;
            ctx.shadowColor = "rgba(60,20,5,0.6)";
            ctx.translate(cx, cy);
            ctx.rotate(rot);
            
            const outer = 18;
            const baseR = 10 + bloom * 24;
            for(let i=0; i<outer; i++){
                let angle = (i/outer) * Math.PI * 2;
                let rad = baseR * (0.65 + Math.sin(angle*2)*0.08);
                let px = Math.cos(angle) * rad;
                let py = Math.sin(angle) * rad * 0.75 - 2;
                ctx.beginPath();
                ctx.ellipse(px, py, 10+bloom*10, 13+bloom*9, angle*0.4, 0, Math.PI*2);
                let grad = ctx.createRadialGradient(px-3, py-2, 3, px+2, py+2, 14);
                grad.addColorStop(0, '#e85b6a');
                grad.addColorStop(0.7, '#b42a3a');
                grad.addColorStop(1, '#7e1a26');
                ctx.fillStyle = grad;
                ctx.fill();
            }
            const mid = 16;
            for(let i=0; i<mid; i++){
                let angle = (i/mid)*Math.PI*2 + 0.4;
                let rad = baseR * 0.5;
                let ix = Math.cos(angle)*rad;
                let iy = Math.sin(angle)*rad*0.7 - 1;
                ctx.beginPath();
                ctx.ellipse(ix, iy, 8+bloom*8, 10+bloom*7, angle, 0, Math.PI*2);
                ctx.fillStyle = `rgba(200, 48, 64, ${0.8+bloom*0.2})`;
                ctx.fill();
            }
            for(let i=0; i<14; i++){
                let angle = i * 0.9;
                let rad = (baseR * 0.3) + Math.sin(angle*5)*3;
                let ix = Math.cos(angle)*rad;
                let iy = Math.sin(angle)*rad*0.6 - 1;
                ctx.beginPath();
                ctx.ellipse(ix, iy, 6+bloom*5, 8+bloom*6, angle, 0, Math.PI*2);
                ctx.fillStyle = `rgb(185, 38, 52)`;
                ctx.fill();
            }
            ctx.beginPath();
            ctx.ellipse(0, -2, 8+bloom*4, 10+bloom*4, 0, 0, Math.PI*2);
            ctx.fillStyle = '#d9682e';
            ctx.fill();
            for(let s=0; s<20; s++){
                let ang = (s/20)*Math.PI*2;
                let len = 6 + bloom*3;
                let sx = Math.cos(ang) * (2+bloom);
                let sy = Math.sin(ang) * (1.5+bloom) - 2;
                ctx.beginPath();
                ctx.moveTo(sx, sy);
                ctx.lineTo(sx + Math.cos(ang)*len, sy + Math.sin(ang)*len*0.6);
                ctx.lineWidth = 1.2;
                ctx.strokeStyle = '#f7c56e';
                ctx.stroke();
                ctx.beginPath();
                ctx.arc(sx + Math.cos(ang)*len, sy + Math.sin(ang)*len*0.6, 1.2, 0, Math.PI*2);
                ctx.fillStyle = '#ffdfa0';
                ctx.fill();
            }
            if(bloom > 0.6){
                for(let d=0; d<8; d++){
                    let dx = (Math.sin(d*1.3)*14) * (bloom);
                    let dy = (Math.cos(d*1.9)*9) - 4;
                    ctx.beginPath();
                    ctx.arc(dx, dy, 1.8, 0, Math.PI*2);
                    ctx.fillStyle = 'rgba(255,255,210,0.65)';
                    ctx.fill();
                    ctx.beginPath();
                    ctx.arc(dx-0.6, dy-0.6, 0.8, 0, Math.PI*2);
                    ctx.fillStyle = 'white';
                    ctx.fill();
                }
            }
            ctx.restore();
        }
        
        function drawRoots(baseX, groundY) {
            ctx.beginPath();
            ctx.moveTo(baseX, groundY);
            ctx.quadraticCurveTo(baseX-14, groundY+15, baseX-28, groundY+38);
            ctx.quadraticCurveTo(baseX-36, groundY+48, baseX-20, groundY+62);
            ctx.strokeStyle = '#7a4a28';
            ctx.lineWidth = 2.2;
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(baseX, groundY);
            ctx.quadraticCurveTo(baseX+18, groundY+12, baseX+32, groundY+30);
            ctx.quadraticCurveTo(baseX+44, groundY+45, baseX+26, groundY+60);
            ctx.stroke();
            for(let r=0; r<10; r++){
                ctx.beginPath();
                ctx.moveTo(baseX-7 + r*2.5, groundY+9);
                ctx.lineTo(baseX-14 + r*3.5, groundY+20+r*2);
                ctx.stroke();
            }
        }
        
        // ---- main render ----
        function render(progress) {
            ctx.clearRect(0,0,W,H);
            let gradSky = ctx.createLinearGradient(0,0,0,H);
            gradSky.addColorStop(0, '#fff2e4');
            gradSky.addColorStop(0.8, '#fbebd2');
            ctx.fillStyle = gradSky;
            ctx.fillRect(0,0,W,H);
            const groundY = H - 80;
            drawSoil(groundY);
            const baseX = W/2 - 10;
            const maxH = 180;
            let height = progress * maxH;
            let sway = 10 * progress + Math.sin(progress * Math.PI) * 4;
            drawRoots(baseX, groundY);
            let tip = drawStem(baseX, groundY, height, progress, sway);
            drawThorns(baseX, groundY, height, progress, sway);
            addLeaves(baseX, groundY, height, progress, sway);
            let bloom = 0;
            if(progress > 0.38) bloom = Math.min(1, (progress-0.38)/0.55);
            if(height > 20 && tip){
                drawRose(tip.tipX, tip.tipY-2, bloom, progress*0.15);
            } else if(progress > 0.32){
                ctx.beginPath();
                ctx.ellipse(baseX+sway*0.6, groundY-height*0.9, 8, 11, 0, 0, Math.PI*2);
                ctx.fillStyle = '#b1232f';
                ctx.fill();
            }
            for(let p=0;p<25;p++){
                let life = (Math.sin(Date.now()*0.0012 + p)*0.5+0.5)*progress;
                if(life>0.15){
                    ctx.beginPath();
                    ctx.arc(baseX + Math.sin(p)*38 + progress*9, groundY-height-10 + Math.cos(p*1.8)*16, 1.8, 0, Math.PI*2);
                    ctx.fillStyle = `rgba(255, 190, 100, ${0.2+life*0.5})`;
                    ctx.fill();
                }
            }
        }
        
        function animate(now){
            if(!animStart) animStart = now;
            let elapsed = now - animStart;
            let raw = Math.min(1, elapsed / GROW_DURATION);
            let ease = 1 - Math.pow(1-raw, 1.6);
            render(ease);
            if(raw < 1){
                animFrame = requestAnimationFrame(animate);
            } else {
                render(1);
                isAnimating = false;
                cancelAnimationFrame(animFrame);
                animFrame = null;
            }
        }
        
        function startGrowth(){
            if(isAnimating) return;
            isAnimating = true;
            animStart = null;
            if(animFrame) cancelAnimationFrame(animFrame);
            animFrame = requestAnimationFrame(animate);
        }
        
        function drawInitial() { render(0); }
        
        magicBtn.addEventListener('click', ()=>{
            startPanel.style.display = 'none';
            animationPanel.style.display = 'block';
            drawInitial();
            setTimeout(()=>{ startGrowth(); }, 50);
        });
        
        drawInitial();
    })();
</script>
</body>
</html># rose-for-fulla-from-ibrahim
