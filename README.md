<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ইসলামিয়া কলেজ আন্তঃ ক্রিকেট টুর্নামেন্ট ২০২৬-৩.০ | VS ও টস ঘর</title>
  <style>
    :root {
      --bg: #07131f;
      --card: #0e2236;
      --accent: #10b981;
      --gold: #f59e0b;
      --blue: #38bdf8;
      --text: #f8fafc;
      --muted: #94a3b8;
    }
    * { box-sizing: border-box; font-family: "Hind Siliguri", "Noto Sans Bengali", system-ui, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at top, #13314d 0%, var(--bg) 65%);
      color: var(--text);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .box {
      width: 100%;
      max-width: 620px;
      background: rgba(14, 34, 54, 0.94);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 22px;
      padding: 26px;
      box-shadow: 0 24px 60px rgba(0,0,0,0.45);
    }
    .badge {
      display: inline-block;
      background: rgba(16,185,129,0.16);
      color: #34d399;
      border: 1px solid rgba(16,185,129,0.35);
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 10px;
    }
    h1 { margin: 0 0 6px; font-size: 24px; line-height: 1.3; }
    p.sub { margin: 0 0 18px; color: var(--muted); font-size: 14px; }
    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 18px;
    }
    .tab {
      padding: 10px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.14);
      background: rgba(7,19,31,0.65);
      color: var(--muted);
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }
    .tab.active {
      background: rgba(16,185,129,0.2);
      color: #fff;
      border-color: var(--accent);
    }
    .panel { display: none; }
    .panel.active { display: block; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; }
    input {
      flex: 1;
      min-width: 170px;
      padding: 13px 15px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.18);
      background: rgba(7,19,31,0.75);
      color: var(--text);
      font-size: 15px;
      outline: none;
    }
    input:focus { border-color: var(--accent); }
    button.main {
      padding: 13px 20px;
      border-radius: 12px;
      border: 0;
      background: linear-gradient(135deg, var(--accent), #059669);
      color: #04130d;
      font-weight: 800;
      font-size: 15px;
      cursor: pointer;
    }
    .vs-tag {
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      color: var(--gold);
      padding: 0 4px;
    }
    .result {
      margin-top: 20px;
      background: rgba(7,19,31,0.7);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 18px;
      padding: 20px;
      display: none;
    }
    .result.show { display: block; animation: pop 0.25s ease; }
    @keyframes pop {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .verdict { font-size: 20px; font-weight: 800; margin: 6px 0; }
    .meter {
      height: 12px;
      background: rgba(255,255,255,0.1);
      border-radius: 999px;
      overflow: hidden;
      margin: 12px 0 8px;
    }
    .meter > div {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--gold), var(--accent));
      transition: width 0.5s ease;
    }
    .meta { font-size: 13px; color: var(--muted); display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap; }
    .roast { margin-top: 12px; font-size: 15px; line-height: 1.55; color: #e2e8f0; }
    .actions {
      margin-top: 14px;
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 8px;
    }
    .copy-btn, .share-btn {
      padding: 12px 14px;
      border-radius: 12px;
      background: rgba(255,255,255,0.09);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.15);
      font-weight: 700;
      cursor: pointer;
    }
    .share-btn {
      background: rgba(56, 189, 248, 0.16);
      border-color: rgba(56, 189, 248, 0.35);
      color: #bae6fd;
    }
    .foot { margin-top: 14px; text-align: center; font-size: 12px; color: var(--muted); }
  </style>
</head>
<body>
  <div class="box">
    <div class="badge">🏏 ৮ ওভারের ধামাকা • ইসলামিয়া কলেজ</div>
    <h1>আন্তঃ ক্রিকেট টুর্নামেন্ট ২০২৬-৩.০</h1>
    <p class="sub">দলের ভাগ্য, মুখোমুখি লড়াই (VS) আর টসের নাটক—সব এক জায়গায়!</p>

    <div class="tabs">
      <button class="tab active" data-tab="solo" type="button">১. দলের ভাগ্য</button>
      <button class="tab" data-tab="vs" type="button">২. VS লড়াই</button>
      <button class="tab" data-tab="toss" type="button">৩. মজার টস</button>
    </div>

    <!-- Tab 1: Solo -->
    <form class="panel active row" id="soloForm">
      <input id="soloTeam" list="sampleTeams" type="text" placeholder="দলের নাম (যেমন: চকবাজার স্ট্রাইকার্স)" required maxlength="40" />
      <button class="main" type="submit">ভাগ্য দেখো</button>
    </form>

    <!-- Tab 2: VS -->
    <form class="panel row" id="vsForm">
      <input id="teamA" list="sampleTeams" type="text" placeholder="১ম দল" required maxlength="30" />
      <div class="vs-tag">VS</div>
      <input id="teamB" list="sampleTeams" type="text" placeholder="২য় দল" required maxlength="30" />
      <button class="main" type="submit">কে জিতবে?</button>
    </form>

    <!-- Tab 3: Toss -->
    <form class="panel row" id="tossForm">
      <input id="tossA" list="sampleTeams" type="text" placeholder="ক্যাপ্টেন/দল ১" required maxlength="30" />
      <input id="tossB" list="sampleTeams" type="text" placeholder="ক্যাপ্টেন/দল ২" required maxlength="30" />
      <button class="main" type="submit">কয়েন ওড়াও</button>
    </form>

    <datalist id="sampleTeams">
      <option value="চকবাজার স্ট্রাইকার্স"></option>
      <option value="কাজির দেওরি রয়্যালস"></option>
      <option value="জিইসি টাইটান্স"></option>
      <option value="আগ্রাবাদ ঈগলস"></option>
    </datalist>

    <div class="result" id="resultBox">
      <div style="font-size:13px;color:var(--muted)" id="labelText"></div>
      <div class="verdict" id="verdictText"></div>
      <div class="meter"><div id="meterBar"></div></div>
      <div class="meta">
        <span id="statText"></span>
        <span>জার্সি #21 স্পেশাল</span>
      </div>
      <div class="roast" id="roastText"></div>
      <div class="actions">
        <button class="copy-btn" id="copyBtn" type="button">ক্যাপশন কপি করো</button>
        <button class="share-btn" id="shareBtn" type="button">শেয়ার</button>
      </div>
    </div>

    <div class="foot">মজার উদ্দেশ্যে তৈরি • আসল ফয়সালা মাঠেই হবে!</div>
  </div>

  <script>
    const soloOutcomes = [
      { verdict: "🏆 চ্যাম্পিয়ন হওয়ার প্রবল দাবিদার!", min: 84, max: 97, roast: "৮ ওভারের ফরম্যাটে ব্যাটিং-বোলিং দুটোতেই আগুন। ফাইনালে ট্রফি ছোঁয়ার চান্স সবচেয়ে বেশি!" },
      { verdict: "🔥 সেমিফাইনাল নিশ্চিত, ফাইনাল ভাগ্যের হাতে", min: 66, max: 82, roast: "মাঝের ওভারে একটু নড়বড়ে হলেও ডেথ ওভারে ঘুরে দাঁড়ায়। ক্যাপ্টেনের মাথা ঠান্ডা থাকলেই কাজ শেষ।" },
      { verdict: "⚡ জায়ান্ট কিলার! ফেভারিটদের কাঁপাবে", min: 55, max: 72, roast: "কাগজে-কলমে কেউ পাত্তা না দিলেও প্রথম ম্যাচেই বড় অঘটন ঘটাতে পারে।" },
      { verdict: "😅 সুপার ওভারে গিয়ে হারের গন্ধ!", min: 35, max: 53, roast: "সব ঠিকই ছিল, শুধু শেষ বলে সিঙ্গেল নিতে গিয়ে রানআউটের নাটকটা বাকি।" },
      { verdict: "🌧️ গ্রুপ পর্বেই বিদায় (অজুহাত রেডি)", min: 15, max: 34, roast: "প্র্যাকটিসে ছক্কা কম, গ্রুপের পর পিচ দোষারোপ বেশি। তবে আড্ডায় এরা চ্যাম্পিয়ন!" }
    ];

    const tossExcuses = [
      "বাতাস উল্টো বইছে, তাই আগে বোলিং নিয়ে বিপক্ষের নার্ভ চেক করব!",
      "আমাদের ওপেনাররা রোদে একটু চকচকে থাকে, তাই আগে ব্যাট করে ভয় দেখাব!",
      "কয়েন পড়েছে ঠিকই, কিন্তু আম্পায়ারের দিকে তাকিয়ে মনে হলো আগে ফিল্ডিংই ভালো!",
      "৮ ওভারের খেলা—আগে রান তুলে প্রতিপক্ষকে হার্টবিট বাড়ানোর প্ল্যান!"
    ];

    function hashString(str) {
      let h = 2166136261;
      const clean = str.trim().toLowerCase();
      for (let i = 0; i < clean.length; i++) {
        h ^= clean.charCodeAt(i);
        h = Math.imul(h, 16777619);
      }
      return Math.abs(h);
    }

    const resultBox = document.getElementById("resultBox");
    const copyBtn = document.getElementById("copyBtn");
    const shareBtn = document.getElementById("shareBtn");
    let lastCaption = "";

    document.querySelectorAll(".tab").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
        document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab + "Form").classList.add("active");
        resultBox.classList.remove("show");
      });
    });

    function showResult(label, verdict, percent, stat, roast) {
      document.getElementById("labelText").textContent = label;
      document.getElementById("verdictText").textContent = verdict;
      document.getElementById("meterBar").style.width = `${Math.max(8, Math.min(100, percent))}%`;
      document.getElementById("statText").textContent = stat;
      document.getElementById("roastText").textContent = roast;
      resultBox.classList.add("show");
      copyBtn.textContent = "ক্যাপশন কপি করো";
      lastCaption = `🏏 ইসলামিয়া কলেজ আন্তঃ ক্রিকেট টুর্নামেন্ট ২০২৬-৩.০\n${label}\n${verdict} (${stat})\n${roast}`;
    }

    document.getElementById("soloForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("soloTeam").value.trim();
      if (!name) return;
      const seed = hashString(name);
      const pick = soloOutcomes[seed % soloOutcomes.length];
      const chance = pick.min + (seed % (pick.max - pick.min + 1));
      showResult(`দল: ${name}`, pick.verdict, chance, `সম্ভাবনা: ${chance}%`, pick.roast);
    });

    document.getElementById("vsForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const a = document.getElementById("teamA").value.trim();
      const b = document.getElementById("teamB").value.trim();
      if (!a || !b) return;
      const seedA = hashString(a + "vs" + b);
      const shareA = 32 + (seedA % 37);
      const shareB = 100 - shareA;
      const winner = shareA >= shareB ? a : b;
      const margin = 6 + (seedA % 24);
      showResult(
        `ম্যাচ: ${a} বনাম ${b}`,
        `⚔️ ${winner} এগিয়ে আছে!`,
        shareA,
        `${a}: ${shareA}% | ${b}: ${shareB}%`,
        `৮ ওভারের হিসাব বলছে, শেষ ওভারে ${margin} রানের থ্রিলার হতে পারে—কিন্তু ক্যাপ্টেনের ক্যাচ মিস না হলে পাল্লা ভারী ${winner}-এর দিকেই।`
      );
    });

    document.getElementById("tossForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const a = document.getElementById("tossA").value.trim();
      const b = document.getElementById("tossB").value.trim();
      if (!a || !b) return;
      const seed = hashString(a + b + "toss");
      const winner = seed % 2 === 0 ? a : b;
      const call = seed % 3 === 0 ? "হেড (Head)" : "টেল (Tail)";
      const excuse = tossExcuses[seed % tossExcuses.length];
      showResult(
        `টস: ${a} vs ${b}`,
        `🪙 ${winner} টসে জিতেছে!`,
        75,
        `কল ছিল: ${call}`,
        `ক্যাপ্টেনের বক্তব্য: "${excuse}"`
      );
    });

    async function copyCaption() {
      if (!lastCaption) return false;
      try {
        await navigator.clipboard.writeText(lastCaption);
        copyBtn.textContent = "কপি হয়েছে ✅";
        return true;
      } catch {
        copyBtn.textContent = "কপি করা যায়নি";
        return false;
      }
    }

    copyBtn.addEventListener("click", copyCaption);

    shareBtn.addEventListener("click", async () => {
      if (!lastCaption) return;
      if (navigator.share) {
        try {
          await navigator.share({ text: lastCaption });
          return;
        } catch {}
      }
      await copyCaption();
    });
  </script>
</body>
</html>
