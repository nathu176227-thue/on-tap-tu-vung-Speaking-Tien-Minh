<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sân Chơi Từ Vựng - Leisure Activities</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,500;0,700;1,600&family=Quicksand:wght@400;500;600;700&family=Caveat:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#f2f9ee;
    --bg2:#e6f4e0;
    --primary:#3f9d5f;
    --primary-dark:#276b3f;
    --primary-light:#c9ecc4;
    --accent:#ffc94a;
    --accent2:#ff8a5c;
    --sky:#7fc7e0;
    --card:#ffffff;
    --text:#1f4030;
    --muted:#6d8c78;
    --correct:#2e9e52;
    --correct-bg:#e3f7e6;
    --wrong:#e0523f;
    --wrong-bg:#fdeae7;
    --shadow: 0 8px 24px rgba(39,107,63,0.12);
    --radius: 18px;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family:'Quicksand',sans-serif;
    background:
      radial-gradient(circle at 10% 10%, var(--bg2), transparent 40%),
      radial-gradient(circle at 90% 20%, var(--primary-light), transparent 45%),
      var(--bg);
    color:var(--text);
    min-height:100vh;
    position:relative;
    overflow-x:hidden;
    padding-bottom:60px;
  }
  h1,h2,h3{font-family:'Fraunces',serif;}
  .float-deco{position:fixed; opacity:0.18; z-index:0; pointer-events:none; animation: floaty 7s ease-in-out infinite;}
  @keyframes floaty{0%,100%{transform:translateY(0px) rotate(0deg);} 50%{transform:translateY(-18px) rotate(8deg);}}
  .deco1{top:6%; left:3%; width:70px; animation-delay:0s;}
  .deco2{top:60%; left:2%; width:60px; animation-delay:1.5s;}
  .deco3{top:12%; right:4%; width:80px; animation-delay:0.8s;}
  .deco4{top:75%; right:6%; width:65px; animation-delay:2.2s;}
  .deco5{top:40%; left:48%; width:50px; animation-delay:3s;}

  .wrap{max-width:920px; margin:0 auto; padding:28px 18px; position:relative; z-index:1;}

  header.hero{
    text-align:center; background:linear-gradient(135deg, var(--primary) 0%, #63b57e 100%);
    color:#fff; border-radius:24px; padding:36px 24px; box-shadow:var(--shadow); position:relative; overflow:hidden;
  }
  header.hero h1{font-size:2.1rem; margin:0 0 8px; font-weight:700;}
  header.hero p{margin:4px 0; opacity:0.95; font-size:0.98rem;}
  .badge-row{display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin-top:16px;}
  .badge{background:rgba(255,255,255,0.18); border:1px solid rgba(255,255,255,0.5); padding:6px 14px; border-radius:999px; font-size:0.82rem;}

  .info-toggle{
    display:block; margin:22px auto 0; background:#fff; color:var(--primary-dark); border:2px solid var(--primary-light);
    border-radius:14px; padding:14px 18px; cursor:pointer; font-family:'Quicksand'; font-weight:600; box-shadow:var(--shadow);
    width:100%; text-align:left; font-size:0.95rem;
  }
  .info-panel{display:none; background:#fff; border-radius:14px; padding:18px 20px; margin-top:8px; box-shadow:var(--shadow); font-size:0.9rem; line-height:1.6;}
  .info-panel.show{display:block;}
  .info-panel ul{margin:8px 0; padding-left:20px;}
  .info-panel li{margin-bottom:4px;}

  .progress-bar-outer{background:#dcefd6; border-radius:999px; height:14px; overflow:hidden; margin-top:16px;}
  .progress-bar-inner{background:linear-gradient(90deg, var(--accent), var(--primary)); height:100%; width:0%; transition:width .4s ease;}

  section.block{
    background:var(--card); border-radius:var(--radius); padding:24px 22px; margin-top:26px; box-shadow:var(--shadow);
    border:1px solid #eaf5e6;
  }
  .block-head{display:flex; align-items:flex-start; gap:12px; margin-bottom:6px;}
  .block-icon{font-size:1.6rem;}
  .block-title{font-size:1.25rem; color:var(--primary-dark); margin:0;}
  .citation{
    font-family:'Caveat',cursive; color:var(--accent2); font-size:1.15rem; margin:0 0 14px; padding-left:2px;
  }
  .subtext{color:var(--muted); font-size:0.88rem; margin-bottom:16px;}

  /* Matching */
  .mini-game{margin-bottom:24px; border:1px dashed var(--primary-light); border-radius:14px; padding:16px;}
  .mini-game h4{margin:0 0 10px; color:var(--primary-dark); font-size:1rem;}
  .match-cols{display:flex; gap:18px; flex-wrap:wrap;}
  .match-col{flex:1; min-width:220px; display:flex; flex-direction:column; gap:8px;}
  .match-item{
    background:var(--bg2); border:2px solid transparent; border-radius:12px; padding:10px 14px; cursor:pointer;
    font-weight:600; transition:all .15s ease; user-select:none; font-size:0.92rem;
  }
  .match-item:hover{border-color:var(--primary-light);}
  .match-item.selected{border-color:var(--primary); background:#dff3d9;}
  .match-item.matched{background:var(--correct-bg); color:var(--correct); cursor:default; opacity:0.75;}
  .match-item.wrong-flash{animation:shake .35s; border-color:var(--wrong); background:var(--wrong-bg);}
  @keyframes shake{0%,100%{transform:translateX(0);} 25%{transform:translateX(-5px);} 75%{transform:translateX(5px);}}
  .mini-progress{font-size:0.8rem; color:var(--muted); margin-top:8px;}

  /* POS sorting */
  .word-bank{display:flex; flex-wrap:wrap; gap:8px; margin-bottom:18px; min-height:40px;}
  .chip{
    background:var(--accent); color:#5a3d00; padding:8px 14px; border-radius:999px; cursor:pointer; font-weight:600;
    font-size:0.88rem; transition:all .15s ease; border:2px solid transparent;
  }
  .chip.selected{border-color:var(--primary-dark); background:#ffdb7d;}
  .chip.placed{opacity:0; pointer-events:none; width:0; padding:0; margin:0;}
  .bins{display:flex; gap:14px; flex-wrap:wrap;}
  .bin{
    flex:1; min-width:180px; background:var(--bg2); border-radius:14px; padding:12px; min-height:120px;
    border:2px solid var(--primary-light);
  }
  .bin h5{margin:0 0 8px; color:var(--primary-dark); font-size:0.9rem;}
  .bin .chip-in-bin{background:var(--correct-bg); color:var(--correct); border:none; margin:4px 4px 0 0; display:inline-block; padding:6px 12px; border-radius:999px; font-size:0.82rem;}
  .bin.wrong-flash{animation:shake .35s; box-shadow:0 0 0 2px var(--wrong) inset;}
  .pos-progress{margin-top:12px; font-size:0.85rem; color:var(--muted);}

  /* Questions common */
  .q{margin-bottom:18px; padding:14px 16px; border-radius:14px; background:#fbfdfa; border:1px solid #eef5ec;}
  .q-text{font-weight:600; margin-bottom:10px; font-size:0.98rem;}
  .q-text .hl{color:var(--primary-dark); font-weight:700;}
  .options{display:flex; flex-direction:column; gap:8px;}
  .opt{
    background:#fff; border:2px solid var(--bg2); border-radius:10px; padding:9px 12px; cursor:pointer; font-size:0.92rem;
    transition:all .15s ease;
  }
  .opt:hover{border-color:var(--primary-light);}
  .opt.selected{border-color:var(--primary); background:var(--primary-light);}
  .opt.correct{border-color:var(--correct); background:var(--correct-bg); color:var(--correct); font-weight:700;}
  .opt.wrong{border-color:var(--wrong); background:var(--wrong-bg); color:var(--wrong);}
  .opt.disabled{pointer-events:none;}

  .tf-btns{display:flex; gap:10px;}
  .tf-btn{flex:1; padding:10px; border-radius:10px; border:2px solid var(--bg2); background:#fff; cursor:pointer; font-weight:700; font-size:0.9rem;}
  .tf-btn.true-btn:hover{border-color:var(--correct);}
  .tf-btn.false-btn:hover{border-color:var(--wrong);}
  .tf-explain{margin-top:8px; font-family:'Caveat',cursive; font-size:1.15rem; color:var(--primary-dark); display:none;}
  .tf-explain.show{display:block;}

  input.text-answer{
    width:100%; max-width:280px; padding:9px 12px; border-radius:10px; border:2px solid var(--bg2); font-family:'Quicksand';
    font-size:0.95rem;
  }
  input.text-answer:focus{outline:none; border-color:var(--primary);}
  .feedback-line{margin-top:8px; font-size:0.85rem; font-weight:600;}
  .feedback-line.ok{color:var(--correct);}
  .feedback-line.bad{color:var(--wrong);}
  .attempts-left{font-size:0.78rem; color:var(--muted); margin-top:4px;}

  .btn{
    background:var(--primary); color:#fff; border:none; padding:11px 22px; border-radius:12px; font-weight:700;
    cursor:pointer; font-family:'Quicksand'; font-size:0.94rem; box-shadow:0 4px 12px rgba(63,157,95,0.3);
    transition:transform .1s ease;
  }
  .btn:hover{transform:translateY(-1px);}
  .btn.small{padding:6px 14px; font-size:0.8rem; box-shadow:none;}
  .btn.retry{background:var(--accent2);}
  .btn.ghost{background:transparent; color:var(--primary-dark); border:2px solid var(--primary-light); box-shadow:none;}
  .btn:disabled{opacity:0.5; cursor:not-allowed; transform:none;}

  .section-score{margin-top:14px; font-weight:700; color:var(--primary-dark);}

  .final-panel{
    background:linear-gradient(135deg, var(--accent) 0%, var(--accent2) 100%); border-radius:20px; padding:28px;
    margin-top:30px; text-align:center; color:#4a2600; box-shadow:var(--shadow); display:none;
  }
  .final-panel.show{display:block;}
  .final-panel h2{margin:0 0 6px; color:#4a2600;}
  .final-score{font-size:2.4rem; font-weight:700; margin:10px 0;}
  .final-msg{font-family:'Caveat',cursive; font-size:1.3rem;}

  .history-panel{margin-top:16px; background:#fff; border-radius:14px; padding:16px; box-shadow:var(--shadow); font-size:0.85rem;}
  .history-panel h4{margin:0 0 8px; color:var(--primary-dark);}
  .history-row{display:flex; justify-content:space-between; padding:4px 0; border-bottom:1px solid #eef5ec;}

  footer.refs{
    margin-top:36px; background:#eef7ea; border-radius:16px; padding:20px 22px; font-size:0.82rem; color:var(--muted);
    line-height:1.7;
  }
  footer.refs h4{color:var(--primary-dark); margin:0 0 8px;}

  @media(max-width:600px){
    .match-cols{flex-direction:column;}
    header.hero h1{font-size:1.6rem;}
  }
</style>
</head>
<body>

<svg class="float-deco deco1" viewBox="0 0 64 64" fill="none"><circle cx="32" cy="32" r="26" fill="#ffffff" stroke="#3f9d5f" stroke-width="3"/><path d="M32 6 L32 58 M6 32 L58 32" stroke="#3f9d5f" stroke-width="2"/><path d="M14 14 Q32 24 50 14 M14 50 Q32 40 50 50" stroke="#3f9d5f" stroke-width="2" fill="none"/></svg>
<svg class="float-deco deco2" viewBox="0 0 64 64" fill="none"><path d="M32 4 L40 24 L60 24 L44 38 L50 58 L32 46 L14 58 L20 38 L4 24 L24 24 Z" fill="#ffc94a" stroke="#e0a53a" stroke-width="2"/></svg>
<svg class="float-deco deco3" viewBox="0 0 64 64" fill="none"><rect x="26" y="4" width="12" height="40" rx="6" fill="#e8dcc8" stroke="#a9895a" stroke-width="2"/><ellipse cx="32" cy="50" rx="16" ry="10" fill="#ff8a5c" stroke="#c9612f" stroke-width="2"/></svg>
<svg class="float-deco deco4" viewBox="0 0 64 64" fill="none"><polygon points="32,4 48,32 32,60 16,32" fill="#7fc7e0" stroke="#4c9db8" stroke-width="2"/><line x1="32" y1="4" x2="32" y2="60" stroke="#4c9db8" stroke-width="1"/></svg>
<svg class="float-deco deco5" viewBox="0 0 64 64" fill="none"><circle cx="32" cy="32" r="24" fill="#ffffff" stroke="#ff8a5c" stroke-width="3"/><path d="M20 20 L44 44 M44 20 L20 44" stroke="#ff8a5c" stroke-width="2"/></svg>

<div class="wrap">

  <header class="hero">
    <h1>🏸 Sân Chơi Từ Vựng 🌿</h1>
    <p>Chủ đề: Leisure Activities - Hoạt động giải trí</p>
    <p>22 từ vựng &middot; 6 phần luyện tập &middot; Ghi nhớ theo khoa học nhận thức</p>
    <div class="badge-row">
      <span class="badge">Retrieval Practice</span>
      <span class="badge">Semantic Clustering</span>
      <span class="badge">Generation Effect</span>
      <span class="badge">Contextual Inference</span>
    </div>
  </header>

  <button class="info-toggle" id="infoToggle">📚 Vì sao bài kiểm tra này được thiết kế như vậy? (bấm để xem)</button>
  <div class="info-panel" id="infoPanel">
    <p>Bài kiểm tra gồm <strong>2 giai đoạn học tập</strong>, dựa trên các nguyên lý khoa học về trí nhớ:</p>
    <ul>
      <li><strong>Giai đoạn 1 - Làm quen (không chấm điểm):</strong> Ghép từ theo nhóm nghĩa giúp não bộ tổ chức từ vựng thành hệ thống (Semantic Clustering - Bower et al., 1969); Phân loại từ theo từ loại giúp xử lý từ ở mức độ sâu hơn (Levels of Processing - Craik &amp; Lockhart, 1972).</li>
      <li><strong>Giai đoạn 2 - Ôn tập chủ động (có chấm điểm):</strong> Điền từ vào chỗ trống buộc não bộ chủ động truy xuất thông tin thay vì chỉ nhận diện (Retrieval Practice - Roediger &amp; Karpicke, 2006); Suy luận nghĩa từ ngữ cảnh rèn kỹ năng đoán nghĩa khi đọc (Contextual Inference - Nation, 2001); Câu Đúng/Sai kèm giải thích giúp đào sâu suy nghĩ về lý do (Elaborative Interrogation - Pressley et al., 1987); Tự viết từ tiếng Anh từ nghĩa tiếng Việt là dạng ôn tập khó nhất và hiệu quả nhất (Generation Effect - Slamecka &amp; Graf, 1978).</li>
      <li>Mỗi câu sai được làm lại tối đa <strong>3 lần</strong>. Điểm số và lịch sử làm bài được lưu lại trên máy của em.</li>
    </ul>
  </div>

  <div class="progress-bar-outer"><div class="progress-bar-inner" id="overallProgress"></div></div>
  <p style="text-align:center; font-size:0.82rem; color:var(--muted); margin-top:6px;" id="overallProgressLabel">Đã hoàn thành 0/6 phần</p>

  <!-- PHẦN 1: MATCHING -->
  <section class="block" id="section1">
    <div class="block-head"><span class="block-icon">🧩</span><h2 class="block-title">Phần 1 - Khởi động: Ghép từ theo nhóm nghĩa</h2></div>
    <p class="citation">"Semantic Clustering" - Bower, Clark, Lesgold &amp; Winzenz (1969)</p>
    <p class="subtext">Bấm vào 1 từ tiếng Anh, sau đó bấm vào nghĩa tiếng Việt tương ứng. Ghép đúng hết tất cả các nhóm nhé! (Phần này không tính điểm, chỉ để làm quen từ)</p>
    <div id="matchingContainer"></div>
  </section>

  <!-- PHẦN 2: POS SORTING -->
  <section class="block" id="section2">
    <div class="block-head"><span class="block-icon">🗂️</span><h2 class="block-title">Phần 2 - Phân loại từ theo từ loại</h2></div>
    <p class="citation">"Levels of Processing" - Craik &amp; Lockhart (1972)</p>
    <p class="subtext">Bấm chọn 1 từ trong "kho từ" bên dưới, rồi bấm vào đúng ô từ loại của nó (Danh từ / Động từ / Tính từ). (Không tính điểm)</p>
    <div class="word-bank" id="posBank"></div>
    <div class="bins">
      <div class="bin" data-pos="n"><h5>Danh từ (n)</h5><div class="bin-content"></div></div>
      <div class="bin" data-pos="v"><h5>Động từ (v)</h5><div class="bin-content"></div></div>
      <div class="bin" data-pos="adj"><h5>Tính từ (adj)</h5><div class="bin-content"></div></div>
    </div>
    <p class="pos-progress" id="posProgress">Đã phân loại: 0/22</p>
  </section>

  <!-- PHẦN 3: CLOZE -->
  <section class="block" id="section3">
    <div class="block-head"><span class="block-icon">✏️</span><h2 class="block-title">Phần 3 - Điền từ vào chỗ trống</h2></div>
    <p class="citation">"Retrieval Practice" - Roediger &amp; Karpicke (2006)</p>
    <p class="subtext">Điền từ tiếng Anh phù hợp vào chỗ trống. Không phân biệt chữ hoa/thường.</p>
    <div id="clozeContainer"></div>
    <button class="btn" id="checkCloze">Kiểm tra Phần 3</button>
    <p class="section-score" id="clozeScore"></p>
  </section>

  <!-- PHẦN 4: MCQ -->
  <section class="block" id="section4">
    <div class="block-head"><span class="block-icon">🤔</span><h2 class="block-title">Phần 4 - Suy luận nghĩa từ ngữ cảnh</h2></div>
    <p class="citation">"Contextual Inference" - Nation (2001)</p>
    <p class="subtext">Đọc câu và chọn nghĩa đúng của từ được in đậm.</p>
    <div id="mcqContainer"></div>
    <button class="btn" id="checkMcq">Kiểm tra Phần 4</button>
    <p class="section-score" id="mcqScore"></p>
  </section>

  <!-- PHẦN 5: TRUE/FALSE -->
  <section class="block" id="section5">
    <div class="block-head"><span class="block-icon">✅</span><h2 class="block-title">Phần 5 - Đúng hay Sai?</h2></div>
    <p class="citation">"Elaborative Interrogation" - Pressley, McDaniel, Turnure, Wood &amp; Ahmad (1987)</p>
    <p class="subtext">Chọn Đúng hoặc Sai, sau đó đọc giải thích để hiểu sâu hơn.</p>
    <div id="tfContainer"></div>
    <button class="btn" id="checkTf">Kiểm tra Phần 5</button>
    <p class="section-score" id="tfScore"></p>
  </section>

  <!-- PHẦN 6: GENERATION -->
  <section class="block" id="section6">
    <div class="block-head"><span class="block-icon">💡</span><h2 class="block-title">Phần 6 - Thử thách: Viết từ tiếng Anh</h2></div>
    <p class="citation">"Generation Effect" - Slamecka &amp; Graf (1978)</p>
    <p class="subtext">Đọc nghĩa tiếng Việt và tự viết ra từ tiếng Anh tương ứng (không có gợi ý). Đây là phần khó nhất!</p>
    <div id="genContainer"></div>
    <button class="btn" id="checkGen">Kiểm tra Phần 6</button>
    <p class="section-score" id="genScore"></p>
  </section>

  <div class="final-panel" id="finalPanel">
    <h2>🏆 Kết quả tổng kết</h2>
    <div class="final-score" id="finalScoreText">0 / 30</div>
    <p class="final-msg" id="finalMsg"></p>
    <button class="btn ghost" id="resetAllBtn">Làm lại toàn bộ bài kiểm tra</button>
  </div>

  <div class="history-panel">
    <h4>📊 Lịch sử làm bài (lưu trên máy này)</h4>
    <div id="historyList"><p style="color:var(--muted);">Chưa có lần làm bài nào.</p></div>
  </div>

  <footer class="refs">
    <h4>Tài liệu tham khảo (Cơ sở khoa học của bài tập)</h4>
    Roediger, H. L., &amp; Karpicke, J. D. (2006). Test-enhanced learning. <em>Psychological Science, 17</em>(3), 249-255.<br>
    Slamecka, N. J., &amp; Graf, P. (1978). The generation effect. <em>Journal of Experimental Psychology, 4</em>(6), 592-604.<br>
    Craik, F. I. M., &amp; Lockhart, R. S. (1972). Levels of processing. <em>Journal of Verbal Learning, 11</em>(6), 671-684.<br>
    Bower, G. H., Clark, M. C., Lesgold, A. M., &amp; Winzenz, D. (1969). Hierarchical retrieval schemes. <em>Journal of Verbal Learning, 8</em>(3), 323-343.<br>
    Pressley, M., McDaniel, M. A., Turnure, J. E., Wood, E., &amp; Ahmad, M. (1987). Generation and precision of elaboration. <em>Journal of Experimental Psychology, 13</em>(2), 291-300.<br>
    Nation, I. S. P. (2001). <em>Learning Vocabulary in Another Language</em>. Cambridge University Press.
  </footer>

</div>

<script>
document.addEventListener('DOMContentLoaded', function(){

  // ---------- INFO TOGGLE ----------
  document.getElementById('infoToggle').addEventListener('click', function(){
    document.getElementById('infoPanel').classList.toggle('show');
  });

  // ================= DATA =================
  const matchingGroups = [
    { title: "Nhóm A - Cảm xúc & sở thích", pairs: [
      {en:"fancy", vi:"mến, thích"},
      {en:"fond", vi:"mến, thích (of)"},
      {en:"keen", vi:"say mê, ham thích (on)"},
      {en:"prefer", vi:"thích hơn"},
      {en:"crazy", vi:"rất thích, quá đam mê"},
      {en:"detest", vi:"căm ghét"},
      {en:"cruel", vi:"độc ác"}
    ]},
    { title: "Nhóm B - Đồ dùng & hoạt động thủ công", pairs: [
      {en:"DIY", vi:"tự làm/sửa/trang trí đồ vật"},
      {en:"origami", vi:"nghệ thuật gấp giấy Nhật Bản"},
      {en:"puzzle", vi:"trò chơi câu đố, giải đố"},
      {en:"kit", vi:"bộ đồ nghề"},
      {en:"bracelet", vi:"vòng đeo tay"}
    ]},
    { title: "Nhóm C - Hoạt động ngoài trời & nghỉ dưỡng", pairs: [
      {en:"fold", vi:"gấp, gập"},
      {en:"snowboarding", vi:"trượt tuyết bằng ván"},
      {en:"outdoor", vi:"ngoài trời"},
      {en:"resort", vi:"khu nghỉ dưỡng"},
      {en:"leisure time", vi:"thời gian rảnh rỗi"}
    ]},
    { title: "Nhóm D - Sức khỏe & giao tiếp", pairs: [
      {en:"balance", vi:"sự cân bằng"},
      {en:"muscle", vi:"cơ bắp"},
      {en:"stay in shape", vi:"giữ dáng"},
      {en:"message", vi:"gửi tin nhắn"},
      {en:"keep in touch", vi:"giữ liên lạc với"}
    ]}
  ];

  const posWords = [
    {word:"balance", pos:"n"}, {word:"bracelet", pos:"n"}, {word:"crazy", pos:"adj"},
    {word:"cruel", pos:"adj"}, {word:"detest", pos:"v"}, {word:"DIY", pos:"n"},
    {word:"fancy", pos:"v"}, {word:"fold", pos:"v"}, {word:"fond", pos:"adj"},
    {word:"keen", pos:"adj"}, {word:"keep in touch", pos:"v"}, {word:"kit", pos:"n"},
    {word:"leisure time", pos:"n"}, {word:"message", pos:"v"}, {word:"muscle", pos:"n"},
    {word:"origami", pos:"n"}, {word:"outdoor", pos:"adj"}, {word:"prefer", pos:"v"},
    {word:"puzzle", pos:"n"}, {word:"resort", pos:"n"}, {word:"snowboarding", pos:"n"},
    {word:"stay in shape", pos:"v"}
  ];

  const clozeItems = [
    {sentence:"The ___ is very important in our life.", answers:["balance"]},
    {sentence:"She likes this ___ so much.", answers:["bracelet"]},
    {sentence:"He is quite ___ about this robot.", answers:["crazy"]},
    {sentence:"In this situation, she is very ___.", answers:["cruel"]},
    {sentence:"She ___ doing housework.", answers:["detests","detest"]},
    {sentence:"His favourite leisure activity is ___.", answers:["diy"]},
    {sentence:"They ___ dancing and listening to music.", answers:["fancy"]},
    {sentence:"She spends two hours ___ paper every day.", answers:["folding","fold"]},
    {sentence:"They are ___ of performing folk dances.", answers:["fond"]},
    {sentence:"Jenny is ___ on drawing the portrait.", answers:["keen"]}
  ];

  const mcqItems = [
    {sentence:"He always helps homeless people in his <span class='hl'>leisure time</span>.", options:["thời gian làm việc","thời gian rảnh rỗi","thời gian ngủ","thời gian di chuyển"], correct:1},
    {sentence:"They always <span class='hl'>message</span> each other about their situation.", options:["gọi điện","gửi tin nhắn","gặp mặt trực tiếp","viết thư tay"], correct:1},
    {sentence:"They always do exercise to develop their <span class='hl'>muscle</span>.", options:["cơ bắp","xương","làn da","mái tóc"], correct:0},
    {sentence:"Mary often spends her free time practising <span class='hl'>origami</span>.", options:["môn thể thao dưới nước","nghệ thuật gấp giấy Nhật Bản","món ăn truyền thống","điệu nhảy dân gian"], correct:1},
    {sentence:"Tom and Peter always play <span class='hl'>outdoor</span> sports.", options:["trong nhà","dưới nước","ngoài trời","trên núi cao"], correct:2},
    {sentence:"They <span class='hl'>prefer</span> folk dances.", options:["ghét","thích hơn","sợ hãi","quên mất"], correct:1}
  ];

  const tfItems = [
    {statement:"Puzzle là một trò chơi câu đố, giải đố.", isTrue:true, explain:"Đúng vậy! Puzzle nghĩa là trò chơi câu đố, giải đố."},
    {statement:"Resort là một loại phương tiện di chuyển.", isTrue:false, explain:"Sai. Resort nghĩa là khu nghỉ dưỡng, không phải phương tiện di chuyển."},
    {statement:"Snowboarding là môn trượt tuyết bằng ván.", isTrue:true, explain:"Chính xác! Snowboarding là sự trượt tuyết bằng ván."},
    {statement:"Stay in shape có nghĩa là 'giữ dáng, giữ sức khỏe cân đối'.", isTrue:true, explain:"Đúng rồi! Stay in shape nghĩa là giữ dáng."},
    {statement:"Cruel miêu tả một người tốt bụng, nhân hậu.", isTrue:false, explain:"Sai. Cruel nghĩa là độc ác, trái ngược với tốt bụng."},
    {statement:"Fold có nghĩa là 'mở ra, trải rộng'.", isTrue:false, explain:"Sai. Fold nghĩa là gấp, gập lại - ngược nghĩa với mở ra."}
  ];

  const genItems = [
    {hint:"mến, thích (dùng với giới từ 'of')", answers:["fond"]},
    {hint:"say mê, ham thích (dùng với giới từ 'on')", answers:["keen"]},
    {hint:"căm ghét", answers:["detest"]},
    {hint:"độc ác", answers:["cruel"]},
    {hint:"nghệ thuật gấp giấy Nhật Bản", answers:["origami"]},
    {hint:"môn trượt tuyết bằng ván", answers:["snowboarding"]},
    {hint:"giữ liên lạc với", answers:["keep in touch"]},
    {hint:"giữ dáng, giữ sức khỏe cân đối", answers:["stay in shape"]}
  ];

  // ================= STATE =================
  const sectionDone = {1:false,2:false,3:false,4:false,5:false,6:false};
  const sectionScores = {3:{score:0,total:clozeItems.length}, 4:{score:0,total:mcqItems.length}, 5:{score:0,total:tfItems.length}, 6:{score:0,total:genItems.length}};

  function updateOverallProgress(){
    const doneCount = Object.values(sectionDone).filter(Boolean).length;
    document.getElementById('overallProgress').style.width = (doneCount/6*100)+'%';
    document.getElementById('overallProgressLabel').textContent = 'Đã hoàn thành ' + doneCount + '/6 phần';
    if(doneCount === 6){ showFinal(); }
  }

  function normalize(str){ return str.trim().toLowerCase().replace(/\s+/g,' '); }

  // ================= PHẦN 1: MATCHING =================
  const matchContainer = document.getElementById('matchingContainer');
  let matchedTotal = 0;
  let matchGoal = 0;
  matchingGroups.forEach(g => matchGoal += g.pairs.length);

  matchingGroups.forEach((group, gIndex) => {
    const gDiv = document.createElement('div');
    gDiv.className = 'mini-game';
    gDiv.innerHTML = '<h4>' + group.title + '</h4><div class="match-cols"><div class="match-col" data-side="en"></div><div class="match-col" data-side="vi"></div></div><p class="mini-progress">Đã ghép: <span class="matched-count">0</span>/' + group.pairs.length + '</p>';
    matchContainer.appendChild(gDiv);

    const enCol = gDiv.querySelector('[data-side="en"]');
    const viCol = gDiv.querySelector('[data-side="vi"]');
    const progressLabel = gDiv.querySelector('.matched-count');

    const enShuffled = [...group.pairs].sort(()=>Math.random()-0.5);
    const viShuffled = [...group.pairs].sort(()=>Math.random()-0.5);

    enShuffled.forEach(pair => {
      const el = document.createElement('div');
      el.className = 'match-item';
      el.textContent = pair.en;
      el.dataset.group = gIndex;
      el.dataset.side = 'en';
      el.dataset.value = pair.en;
      enCol.appendChild(el);
    });
    viShuffled.forEach(pair => {
      const el = document.createElement('div');
      el.className = 'match-item';
      el.textContent = pair.vi;
      el.dataset.group = gIndex;
      el.dataset.side = 'vi';
      el.dataset.value = pair.en; // store correct english key for matching
      viCol.appendChild(el);
    });

    let selectedEn = null;
    let selectedVi = null;
    let localMatched = 0;

    gDiv.addEventListener('click', function(e){
      const item = e.target.closest('.match-item');
      if(!item || item.classList.contains('matched')) return;
      if(item.dataset.side === 'en'){
        if(selectedEn) selectedEn.classList.remove('selected');
        selectedEn = item;
        item.classList.add('selected');
      } else {
        if(selectedVi) selectedVi.classList.remove('selected');
        selectedVi = item;
        item.classList.add('selected');
      }
      if(selectedEn && selectedVi){
        if(selectedEn.dataset.value === selectedVi.dataset.value){
          selectedEn.classList.remove('selected');
          selectedVi.classList.remove('selected');
          selectedEn.classList.add('matched');
          selectedVi.classList.add('matched');
          localMatched++;
          matchedTotal++;
          progressLabel.textContent = localMatched;
          selectedEn = null; selectedVi = null;
          if(localMatched === group.pairs.length){
            gDiv.style.borderColor = 'var(--correct)';
          }
          if(matchedTotal === matchGoal){
            sectionDone[1] = true;
            updateOverallProgress();
          }
        } else {
          selectedEn.classList.add('wrong-flash');
          selectedVi.classList.add('wrong-flash');
          setTimeout(()=>{
            if(selectedEn){selectedEn.classList.remove('selected','wrong-flash');}
            if(selectedVi){selectedVi.classList.remove('selected','wrong-flash');}
            selectedEn = null; selectedVi = null;
          }, 400);
        }
      }
    });
  });

  // ================= PHẦN 2: POS SORTING =================
  const posBank = document.getElementById('posBank');
  const shuffledPos = [...posWords].sort(()=>Math.random()-0.5);
  shuffledPos.forEach(item => {
    const chip = document.createElement('div');
    chip.className = 'chip';
    chip.textContent = item.word;
    chip.dataset.word = item.word;
    chip.dataset.pos = item.pos;
    posBank.appendChild(chip);
  });

  let selectedChip = null;
  let posPlacedCount = 0;

  posBank.addEventListener('click', function(e){
    const chip = e.target.closest('.chip');
    if(!chip) return;
    if(selectedChip) selectedChip.classList.remove('selected');
    selectedChip = chip;
    chip.classList.add('selected');
  });

  document.querySelectorAll('.bin').forEach(bin => {
    bin.addEventListener('click', function(){
      if(!selectedChip) return;
      const binPos = bin.dataset.pos;
      if(selectedChip.dataset.pos === binPos){
        const label = document.createElement('span');
        label.className = 'chip-in-bin';
        label.textContent = selectedChip.dataset.word;
        bin.querySelector('.bin-content').appendChild(label);
        selectedChip.classList.add('placed');
        selectedChip = null;
        posPlacedCount++;
        document.getElementById('posProgress').textContent = 'Đã phân loại: ' + posPlacedCount + '/22';
        if(posPlacedCount === posWords.length){
          sectionDone[2] = true;
          updateOverallProgress();
        }
      } else {
        bin.classList.add('wrong-flash');
        setTimeout(()=>{ bin.classList.remove('wrong-flash'); }, 400);
        selectedChip.classList.remove('selected');
        selectedChip = null;
      }
    });
  });

  // ================= PHẦN 3: CLOZE =================
  const clozeContainer = document.getElementById('clozeContainer');
  clozeItems.forEach((item, idx) => {
    const qDiv = document.createElement('div');
    qDiv.className = 'q';
    qDiv.dataset.idx = idx;
    qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. ' + item.sentence.replace('___','<input type="text" class="text-answer" data-idx="'+idx+'">') + '</div><div class="feedback-line" data-idx="'+idx+'"></div><p class="attempts-left" data-idx="'+idx+'">Còn 3 lần thử</p>';
    clozeContainer.appendChild(qDiv);
  });
  const clozeAttempts = clozeItems.map(()=>3);
  const clozeCorrectState = clozeItems.map(()=>false);
  const clozeChecked = clozeItems.map(()=>false);

  function checkClozeQuestion(idx){
    if(clozeCorrectState[idx]) return;
    const input = clozeContainer.querySelector('input[data-idx="'+idx+'"]');
    const feedback = clozeContainer.querySelector('.feedback-line[data-idx="'+idx+'"]');
    const attemptsLabel = clozeContainer.querySelector('.attempts-left[data-idx="'+idx+'"]');
    const userVal = normalize(input.value);
    const correctAnswers = clozeItems[idx].answers.map(a=>normalize(a));
    if(correctAnswers.includes(userVal)){
      feedback.textContent = '✓ Chính xác!';
      feedback.className = 'feedback-line ok';
      input.disabled = true;
      clozeCorrectState[idx] = true;
      attemptsLabel.textContent = '';
      sectionScores[3].score++;
    } else {
      clozeAttempts[idx]--;
      if(clozeAttempts[idx] <= 0){
        feedback.textContent = '✗ Đáp án đúng: ' + clozeItems[idx].answers[0];
        feedback.className = 'feedback-line bad';
        input.disabled = true;
        attemptsLabel.textContent = '';
      } else {
        feedback.textContent = '✗ Chưa đúng, thử lại nhé.';
        feedback.className = 'feedback-line bad';
        attemptsLabel.textContent = 'Còn ' + clozeAttempts[idx] + ' lần thử';
      }
    }
  }

  document.getElementById('checkCloze').addEventListener('click', function(){
    clozeItems.forEach((item, idx) => {
      if(!clozeCorrectState[idx] && clozeAttempts[idx] > 0){
        checkClozeQuestion(idx);
      }
    });
    renderClozeRetryButtons();
    const allDone = clozeItems.every((item,idx)=> clozeCorrectState[idx] || clozeAttempts[idx] <= 0);
    document.getElementById('clozeScore').textContent = 'Điểm Phần 3: ' + sectionScores[3].score + '/' + sectionScores[3].total;
    if(allDone){
      sectionDone[3] = true;
      updateOverallProgress();
      this.disabled = true;
    }
  });

  function renderClozeRetryButtons(){
    clozeItems.forEach((item, idx) => {
      const qDiv = clozeContainer.querySelector('.q[data-idx="'+idx+'"]');
      const attemptsLabel = qDiv.querySelector('.attempts-left[data-idx="'+idx+'"]');
      if(!clozeCorrectState[idx] && clozeAttempts[idx] > 0 && !qDiv.querySelector('.btn.retry')){
        const retryBtn = document.createElement('button');
        retryBtn.className = 'btn retry small';
        retryBtn.textContent = 'Làm lại';
        retryBtn.dataset.idx = idx;
        retryBtn.addEventListener('click', function(){
          checkClozeQuestion(idx);
          document.getElementById('clozeScore').textContent = 'Điểm Phần 3: ' + sectionScores[3].score + '/' + sectionScores[3].total;
          if(clozeCorrectState[idx] || clozeAttempts[idx] <= 0){
            retryBtn.remove();
          }
          const allDone = clozeItems.every((it,i)=> clozeCorrectState[i] || clozeAttempts[i] <= 0);
          if(allDone){ sectionDone[3] = true; updateOverallProgress(); }
        });
        attemptsLabel.after(retryBtn);
      }
    });
  }

  // ================= PHẦN 4: MCQ =================
  const mcqContainer = document.getElementById('mcqContainer');
  mcqItems.forEach((item, idx) => {
    const qDiv = document.createElement('div');
    qDiv.className = 'q';
    qDiv.dataset.idx = idx;
    let optsHtml = '<div class="options" data-idx="'+idx+'">';
    item.options.forEach((opt, oIdx) => {
      optsHtml += '<div class="opt" data-idx="'+idx+'" data-opt="'+oIdx+'">' + opt + '</div>';
    });
    optsHtml += '</div>';
    qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. ' + item.sentence + '</div>' + optsHtml + '<p class="attempts-left" data-idx="'+idx+'">Còn 3 lần thử</p>';
    mcqContainer.appendChild(qDiv);
  });
  const mcqAttempts = mcqItems.map(()=>3);
  const mcqCorrectState = mcqItems.map(()=>false);

  function checkMcqQuestion(idx, chosenOpt){
    if(mcqCorrectState[idx]) return;
    const qDiv = mcqContainer.querySelector('.q[data-idx="'+idx+'"]');
    const opts = qDiv.querySelectorAll('.opt');
    const attemptsLabel = qDiv.querySelector('.attempts-left[data-idx="'+idx+'"]');
    const isCorrect = chosenOpt === mcqItems[idx].correct;
    if(isCorrect){
      opts[chosenOpt].classList.add('correct');
      opts.forEach(o=>o.classList.add('disabled'));
      mcqCorrectState[idx] = true;
      sectionScores[4].score++;
      attemptsLabel.textContent = '✓ Chính xác!';
    } else {
      mcqAttempts[idx]--;
      opts[chosenOpt].classList.add('wrong');
      setTimeout(()=>{ opts[chosenOpt].classList.remove('wrong'); }, 500);
      if(mcqAttempts[idx] <= 0){
        opts[mcqItems[idx].correct].classList.add('correct');
        opts.forEach(o=>o.classList.add('disabled'));
        attemptsLabel.textContent = 'Đã hết lượt. Đáp án đúng đã hiện màu xanh.';
      } else {
        attemptsLabel.textContent = 'Còn ' + mcqAttempts[idx] + ' lần thử';
      }
    }
  }

  mcqContainer.addEventListener('click', function(e){
    const opt = e.target.closest('.opt');
    if(!opt || opt.classList.contains('disabled')) return;
    const idx = parseInt(opt.dataset.idx);
    const oIdx = parseInt(opt.dataset.opt);
    if(mcqAttempts[idx] > 0 && !mcqCorrectState[idx]){
      checkMcqQuestion(idx, oIdx);
    }
  });

  document.getElementById('checkMcq').addEventListener('click', function(){
    document.getElementById('mcqScore').textContent = 'Điểm Phần 4: ' + sectionScores[4].score + '/' + sectionScores[4].total;
    const allDone = mcqItems.every((item,idx)=> mcqCorrectState[idx] || mcqAttempts[idx] <= 0);
    if(allDone){
      sectionDone[4] = true;
      updateOverallProgress();
    } else {
      alert('Em hãy chọn đáp án cho tất cả các câu trước khi kiểm tra nhé!');
    }
  });

  // ================= PHẦN 5: TRUE/FALSE =================
  const tfContainer = document.getElementById('tfContainer');
  tfItems.forEach((item, idx) => {
    const qDiv = document.createElement('div');
    qDiv.className = 'q';
    qDiv.dataset.idx = idx;
    qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. ' + item.statement + '</div>' +
      '<div class="tf-btns"><button class="tf-btn true-btn" data-idx="'+idx+'" data-choice="true">Đúng</button>' +
      '<button class="tf-btn false-btn" data-idx="'+idx+'" data-choice="false">Sai</button></div>' +
      '<p class="tf-explain" data-idx="'+idx+'">' + item.explain + '</p>' +
      '<p class="attempts-left" data-idx="'+idx+'"></p>';
    tfContainer.appendChild(qDiv);
  });
  const tfAnswered = tfItems.map(()=>false);

  tfContainer.addEventListener('click', function(e){
    const btn = e.target.closest('.tf-btn');
    if(!btn) return;
    const idx = parseInt(btn.dataset.idx);
    if(tfAnswered[idx]) return;
    const qDiv = tfContainer.querySelector('.q[data-idx="'+idx+'"]');
    const chosen = btn.dataset.choice === 'true';
    const isCorrect = chosen === tfItems[idx].isTrue;
    const explainEl = qDiv.querySelector('.tf-explain');
    explainEl.classList.add('show');
    const attemptsLabel = qDiv.querySelector('.attempts-left[data-idx="'+idx+'"]');
    if(isCorrect){
      btn.style.background = 'var(--correct-bg)';
      btn.style.borderColor = 'var(--correct)';
      attemptsLabel.textContent = '✓ Chính xác!';
      sectionScores[5].score++;
    } else {
      btn.style.background = 'var(--wrong-bg)';
      btn.style.borderColor = 'var(--wrong)';
      attemptsLabel.textContent = '✗ Chưa đúng.';
    }
    qDiv.querySelectorAll('.tf-btn').forEach(b => b.disabled = true);
    tfAnswered[idx] = true;
  });

  document.getElementById('checkTf').addEventListener('click', function(){
    document.getElementById('tfScore').textContent = 'Điểm Phần 5: ' + sectionScores[5].score + '/' + sectionScores[5].total;
    const allDone = tfAnswered.every(Boolean);
    if(allDone){
      sectionDone[5] = true;
      updateOverallProgress();
    } else {
      alert('Em hãy trả lời tất cả các câu Đúng/Sai trước khi kiểm tra nhé!');
    }
  });

  // ================= PHẦN 6: GENERATION =================
  const genContainer = document.getElementById('genContainer');
  genItems.forEach((item, idx) => {
    const qDiv = document.createElement('div');
    qDiv.className = 'q';
    qDiv.dataset.idx = idx;
    qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. Nghĩa: "' + item.hint + '" → <input type="text" class="text-answer" data-idx="'+idx+'" placeholder="Viết từ tiếng Anh..."></div>' +
      '<div class="feedback-line" data-idx="'+idx+'"></div><p class="attempts-left" data-idx="'+idx+'">Còn 3 lần thử</p>';
    genContainer.appendChild(qDiv);
  });
  const genAttempts = genItems.map(()=>3);
  const genCorrectState = genItems.map(()=>false);

  function checkGenQuestion(idx){
    if(genCorrectState[idx]) return;
    const input = genContainer.querySelector('input[data-idx="'+idx+'"]');
    const feedback = genContainer.querySelector('.feedback-line[data-idx="'+idx+'"]');
    const attemptsLabel = genContainer.querySelector('.attempts-left[data-idx="'+idx+'"]');
    const userVal = normalize(input.value);
    const correctAnswers = genItems[idx].answers.map(a=>normalize(a));
    if(correctAnswers.includes(userVal)){
      feedback.textContent = '✓ Chính xác!';
      feedback.className = 'feedback-line ok';
      input.disabled = true;
      genCorrectState[idx] = true;
      attemptsLabel.textContent = '';
      sectionScores[6].score++;
    } else {
      genAttempts[idx]--;
      if(genAttempts[idx] <= 0){
        feedback.textContent = '✗ Đáp án đúng: ' + genItems[idx].answers[0];
        feedback.className = 'feedback-line bad';
        input.disabled = true;
        attemptsLabel.textContent = '';
      } else {
        feedback.textContent = '✗ Chưa đúng, thử lại nhé.';
        feedback.className = 'feedback-line bad';
        attemptsLabel.textContent = 'Còn ' + genAttempts[idx] + ' lần thử';
      }
    }
  }

  document.getElementById('checkGen').addEventListener('click', function(){
    genItems.forEach((item, idx) => {
      if(!genCorrectState[idx] && genAttempts[idx] > 0){
        checkGenQuestion(idx);
      }
    });
    renderGenRetryButtons();
    document.getElementById('genScore').textContent = 'Điểm Phần 6: ' + sectionScores[6].score + '/' + sectionScores[6].total;
    const allDone = genItems.every((item,idx)=> genCorrectState[idx] || genAttempts[idx] <= 0);
    if(allDone){
      sectionDone[6] = true;
      updateOverallProgress();
      this.disabled = true;
    }
  });

  function renderGenRetryButtons(){
    genItems.forEach((item, idx) => {
      const qDiv = genContainer.querySelector('.q[data-idx="'+idx+'"]');
      const attemptsLabel = qDiv.querySelector('.attempts-left[data-idx="'+idx+'"]');
      if(!genCorrectState[idx] && genAttempts[idx] > 0 && !qDiv.querySelector('.btn.retry')){
        const retryBtn = document.createElement('button');
        retryBtn.className = 'btn retry small';
        retryBtn.textContent = 'Làm lại';
        retryBtn.dataset.idx = idx;
        retryBtn.addEventListener('click', function(){
          checkGenQuestion(idx);
          document.getElementById('genScore').textContent = 'Điểm Phần 6: ' + sectionScores[6].score + '/' + sectionScores[6].total;
          if(genCorrectState[idx] || genAttempts[idx] <= 0){
            retryBtn.remove();
          }
          const allDone = genItems.every((it,i)=> genCorrectState[i] || genAttempts[i] <= 0);
          if(allDone){ sectionDone[6] = true; updateOverallProgress(); }
        });
        attemptsLabel.after(retryBtn);
      }
    });
  }

  // ================= FINAL PANEL + HISTORY =================
  const HISTORY_KEY = 'leisure_vocab_test_history';

  function showFinal(){
    const totalScore = sectionScores[3].score + sectionScores[4].score + sectionScores[5].score + sectionScores[6].score;
    const totalMax = sectionScores[3].total + sectionScores[4].total + sectionScores[5].total + sectionScores[6].total;
    document.getElementById('finalScoreText').textContent = totalScore + ' / ' + totalMax;
    let msg = '';
    const pct = totalScore/totalMax;
    if(pct >= 0.9) msg = 'Xuất sắc! Em đã nắm rất vững từ vựng bài này! 🌟';
    else if(pct >= 0.7) msg = 'Rất tốt! Em chỉ cần ôn lại một vài từ nữa thôi! 💪';
    else if(pct >= 0.5) msg = 'Khá ổn! Hãy ôn lại các từ còn sai để nhớ lâu hơn nhé! 📖';
    else msg = 'Em nên ôn lại bài từ vựng và làm lại bài kiểm tra nhé! Cố lên! 🌱';
    document.getElementById('finalMsg').textContent = msg;
    document.getElementById('finalPanel').classList.add('show');

    let history = [];
    try{ history = JSON.parse(localStorage.getItem(HISTORY_KEY)) || []; }catch(e){ history = []; }
    history.push({date: new Date().toLocaleString('vi-VN'), score: totalScore, total: totalMax});
    localStorage.setItem(HISTORY_KEY, JSON.stringify(history));
    renderHistory();
  }

  function renderHistory(){
    let history = [];
    try{ history = JSON.parse(localStorage.getItem(HISTORY_KEY)) || []; }catch(e){ history = []; }
    const listEl = document.getElementById('historyList');
    if(history.length === 0){
      listEl.innerHTML = '<p style="color:var(--muted);">Chưa có lần làm bài nào.</p>';
      return;
    }
    listEl.innerHTML = '';
    history.slice().reverse().forEach(h => {
      const row = document.createElement('div');
      row.className = 'history-row';
      row.innerHTML = '<span>' + h.date + '</span><span>' + h.score + '/' + h.total + '</span>';
      listEl.appendChild(row);
    });
  }
  renderHistory();

  document.getElementById('resetAllBtn').addEventListener('click', function(){
    if(confirm('Em có chắc muốn làm lại toàn bộ bài kiểm tra không? Bài làm hiện tại sẽ mất.')){
      location.reload();
    }
  });

});
</script>

</body>
</html>
