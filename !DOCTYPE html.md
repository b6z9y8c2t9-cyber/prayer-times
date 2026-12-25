<!DOCTYPE html>  
<html lang=**"**ar**"** dir=**"**rtl**"**>  
<head>  
<meta charset=**"**UTF-8**"**>  
<meta name=**"**viewport**"** content=**"**width=device-width, initial-scale=1.0**"**>  
<title>**مواقيت** **الصلاة** **والقرآن** **الكريم**</title>  
<link rel=**"**preconnect**"** href=**"**https://fonts.googleapis.com**"**>  
<link rel=**"**preconnect**"** href=**"**https://fonts.gstatic.com**"** crossorigin>  
<link href=**"**https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Amiri+Quran&display=swap**"** rel=**"**stylesheet**"**>  
<style>  
:root{  
  --bg:#0a1a14; --card:#12291f; --card2:#173327;  
  --accent:#d4af37; --accent2:#e8c860;  
  --text:#e8f0ea; --muted:#8fa89a; --border:#1f4535;  
}  
*{box-sizing:border-box;margin:0;padding:0}  
body{  
  font-family:**'**Cairo**'**,sans-serif;  
  background:radial-gradient**(**circle at 50% 0%, #143024 0%, #0a1a14 60%**)**;  
  color:var**(**--text**)**; min-height:100vh; padding-bottom:60px;  
  line-height:1.7;  
}  
.container{max-width:860px;margin:0 auto;padding:20px}  
header{text-align:center;padding:24px 0 12px}  
header h1{font-size:1.9rem;font-weight:800;color:var**(**--accent2**)**}  
header .sub{color:var**(**--muted**)**;font-size:.9rem;margin-top:4px}  
.card{  
  background:linear-gradient**(**180deg,var**(**--card2**)**,var**(**--card**))**;  
  border:1px solid var**(**--border**)**; border-radius:16px;  
  padding:18px; margin-bottom:18px;  
  box-shadow:0 8px 24px rgba**(**0,0,0,.25**)**;  
}  
.card h2{font-size:1.05rem;color:var**(**--accent2**)**;margin-bottom:12px}  
/* Location bar */  
.loc-bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px}  
.loc-bar input{  
  flex:1;min-width:140px;padding:10px 14px;border-radius:10px;  
  border:1px solid var**(**--border**)**;background:#0d231a;color:var**(**--text**)**;  
  font-family:inherit;font-size:.95rem;  
}  
.loc-bar input::placeholder{color:var**(**--muted**)**}  
button{  
  font-family:inherit;font-size:.9rem;font-weight:600;  
  padding:10px 16px;border-radius:10px;border:none;cursor:pointer;  
  background:linear-gradient**(**180deg,var**(**--accent2**)**,var**(**--accent**))**;  
  color:#1a2b1f; transition:transform .15s, filter .15s;  
}  
button:hover{filter:brightness**(**1.08**)**}  
button:active{transform:scale**(**.97**)**}  
button.ghost{  
  background:transparent;border:1px solid var**(**--border**)**;color:var**(**--text**)**;  
}  
.city-name{color:var**(**--accent2**)**;font-weight:700;font-size:.95rem}  
.hijri{color:var**(**--muted**)**;font-size:.85rem;margin-top:2px}  
/* Countdown */  
.countdown{  
  text-align:center;padding:22px 10px;  
  background:linear-gradient**(**135deg,#173327,#0e241a**)**;  
  border:1px solid var**(**--border**)**;border-radius:16px;margin-bottom:18px;  
}  
.countdown .label{color:var**(**--muted**)**;font-size:.85rem}  
.countdown .prayer{font-size:1.6rem;font-weight:800;color:var**(**--accent2**)**;margin:2px 0}  
.countdown .timer{font-size:1.35rem;font-weight:700;color:var**(**--text**)**;letter-spacing:1px;direction:ltr}  
/* Prayer grid */  
.grid{display:grid;grid-template-columns:repeat**(**auto-fill,minmax**(**150px,1fr**))**;gap:12px}  
.prayer-card{  
  background:#0d231a;border:1px solid var**(**--border**)**;border-radius:14px;  
  padding:14px;text-align:center;position:relative;transition:.2s;  
}  
.prayer-card.next{border-color:var**(**--accent**)**;box-shadow:0 0 0 1px var**(**--accent**)**,0 6px 18px rgba**(**212,175,55,.18**)**}  
.prayer-card.passed{opacity:.55}  
.prayer-name{font-weight:700;color:var**(**--accent2**)**;font-size:1rem}  
.prayer-adhan{font-size:1.35rem;font-weight:800;margin:4px 0;direction:ltr}  
.prayer-iqamah{font-size:.8rem;color:var**(**--muted**)**}  
.prayer-iqamah.muted{opacity:.4}  
.badge{  
  position:absolute;top:-9px;right:10px;background:var**(**--accent**)**;color:#1a2b1f;  
  font-size:.68rem;font-weight:800;padding:2px 8px;border-radius:20px;  
}  
/* Settings */  
.offset-grid{display:grid;grid-template-columns:repeat**(**auto-fill,minmax**(**120px,1fr**))**;gap:10px}  
.offset-grid label{font-size:.85rem;color:var**(**--muted**)**;display:flex;flex-direction:column;gap:4px}  
.offset-grid input{  
  padding:8px;border-radius:8px;border:1px solid var**(**--border**)**;  
  background:#0d231a;color:var**(**--text**)**;font-family:inherit;text-align:center;  
}  
/* Quran */  
.quran-controls{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;align-items:center}  
.quran-controls select{  
  flex:1;min-width:160px;padding:10px 14px;border-radius:10px;  
  border:1px solid var**(**--border**)**;background:#0d231a;color:var**(**--text**)**;  
  font-family:inherit;font-size:.95rem;  
}  
#quranTitle{font-weight:700;color:var**(**--accent2**)**;margin-bottom:10px}  
#quranText{  
  font-family:**'**Amiri Quran**'**,**'**Cairo**'**,serif;  
  font-size:1.45rem;line-height:2.4;text-align:justify;  
  background:#0d231a;border:1px solid var**(**--border**)**;border-radius:12px;  
  padding:18px;max-height:420px;overflow-y:auto;  
}  
.ayah-num{color:var**(**--accent**)**;font-size:.95rem;font-weight:700}  
audio{width:100%;margin-top:12px;filter:invert**(**.9**)** hue-rotate**(**180deg**)**}  
.loading{color:var**(**--muted**)**;text-align:center;padding:20px}  
footer{text-align:center;color:var**(**--muted**)**;font-size:.78rem;padding:20px}  
@media**(**max-width:520px**)**{  
  header h1{font-size:1.5rem}  
  #quranText{font-size:1.25rem;line-height:2.1}  
}  
</style>  
</head>  
<body>  
<div class=**"**container**"**>  
  <header>  
    <h1>🕌 **مواقيت** **الصلاة**</h1>  
    <div class=**"**sub**"**>**مواقيت** **الصلاة** **والإقامة** **والقرآن** **الكريم**</div>  
  </header>  
  
  <!-- Location -->  
  <div class=**"**card**"**>  
    <div class=**"**loc-bar**"**>  
      <input id=**"**cityInput**"** placeholder=**"اكتب** **اسم** **مدينتك** **(مثال**: **الرياض)"**>  
      <button onclick=**"**searchCity**()"**>**بحث**</button>  
      <button class=**"**ghost**"** onclick=**"**useGeolocation**()"**>📍 **موقعي**</button>  
    </div>  
    <div class=**"**city-name**"** id=**"**cityName**"**>**مكة** **المكرمة**</div>  
    <div class=**"**hijri**"** id=**"**hijriDate**"**></div>  
  </div>  
  
  <!-- Countdown -->  
  <div class=**"**countdown**"**>  
    <div class=**"**label**"**>**الصلاة** **القادمة**</div>  
    <div class=**"**prayer**"** id=**"**nextPrayerName**"**>—</div>  
    <div class=**"**timer**"** id=**"**countdownTimer**"**>--:--:--</div>  
  </div>  
  
  <!-- Prayer times -->  
  <div class=**"**card**"**>  
    <h2>🕰️ **مواقيت** **اليوم** **والإقامة**</h2>  
    <div class=**"**grid**"** id=**"**prayerGrid**"**>  
      <div class=**"**loading**"**>**جاري** **تحميل** **المواقيت**...</div>  
    </div>  
  </div>  
  
  <!-- Iqamah settings -->  
  <div class=**"**card**"**>  
    <h2>⚙️ **إعدادات** **الإقامة** **(بالدقائق** **بعد** **الأذان)**</h2>  
    <div class=**"**offset-grid**"**>  
      <label>**الفجر** <input type=**"**number**"** data-off=**"**Fajr**"** min=**"**0**"** max=**"**90**"**></label>  
      <label>**الظهر** <input type=**"**number**"** data-off=**"**Dhuhr**"** min=**"**0**"** max=**"**90**"**></label>  
      <label>**العصر** <input type=**"**number**"** data-off=**"**Asr**"** min=**"**0**"** max=**"**90**"**></label>  
      <label>**المغرب** <input type=**"**number**"** data-off=**"**Maghrib**"** min=**"**0**"** max=**"**90**"**></label>  
      <label>**العشاء** <input type=**"**number**"** data-off=**"**Isha**"** min=**"**0**"** max=**"**90**"**></label>  
    </div>  
    <div style=**"**margin-top:12px**"**><button onclick=**"**saveOffsets**()"**>**حفظ** **الإعدادات**</button></div>  
  </div>  
  
  <!-- Quran -->  
  <div class=**"**card**"**>  
    <h2>📖 **القرآن** **الكريم**</h2>  
    <div class=**"**quran-controls**"**>  
      <select id=**"**surahSelect**"** onchange=**"**loadSurah**(**this.value**)"**></select>  
    </div>  
    <div id=**"**quranTitle**"**></div>  
    <div id=**"**quranText**"**><div class=**"**loading**"**>**جاري** **تحميل** **السور**...</div></div>  
    <audio id=**"**quranAudio**"** controls></audio>  
  </div>  
  
  <footer>**المصادر**: Aladhan · AlQuran Cloud · Open-Meteo</footer>  
</div>  
  
<script>  
/* ================= State ================= */  
const state = {  
  lat: 21.4225, lon: 39.8262, city: **'مكة** **المكرمة'**,  
  method: 4, // 4 = Umm Al-Qura  
  timings: null, timingsTomorrow: null,  
  offsets: { Fajr:20, Dhuhr:15, Asr:15, Maghrib:5, Isha:15 }  
};  
const PRAYERS = [  
  {key:**'**Fajr**'**, ar:**'الفجر'**}, {key:**'**Sunrise**'**, ar:**'الشروق'**},  
  {key:**'**Dhuhr**'**, ar:**'الظهر'**}, {key:**'**Asr**'**, ar:**'العصر'**},  
  {key:**'**Maghrib**'**, ar:**'المغرب'**}, {key:**'**Isha**'**, ar:**'العشاء'**}  
];  
const OBLIGATORY = [**'**Fajr**'**,**'**Dhuhr**'**,**'**Asr**'**,**'**Maghrib**'**,**'**Isha**'**];  
  
/* ================= Helpers ================= */  
const $ = id => document.getElementById**(**id**)**;  
function cleanTime**(**t**)**{ return t.split**('** **')**[0]; }  
function toMin**(**hhmm**)**{ const [h,m]=hhmm.split**('**:**')**.map**(**Number**)**; return h*60+m; }  
function fmt24**(**min**)**{ min=**((**min%1440**)**+1440**)**%1440;  
  return String**(**Math.floor**(**min/60**))**.padStart**(**2,**'**0**')**+**'**:**'**+String**(**min%60**)**.padStart**(**2,**'**0**')**; }  
function to12**(**hhmm**)**{  
  const [h,m]=hhmm.split**('**:**')**.map**(**Number**)**;  
  const p = h>=12?**'م'**:**'ص'**; let hh=h%12; if**(**hh===0**)** hh=12;  
  return `${hh}:${String**(**m**)**.padStart**(**2,**'**0**')**} ${p}`;  
}  
  
/* ================= Offsets storage ================= */  
function loadOffsets**()**{  
  try{ const s=localStorage.getItem**('**iqamahOffsets**')**;  
    if**(**s**)** state.offsets={...state.offsets,...JSON.parse**(**s**)**}; }catch**(**e**)**{}  
}  
function saveOffsets**()**{  
  document.querySelectorAll**('**[data-off]**')**.forEach**(**inp=>{  
    state.offsets[inp.dataset.off] = Math.max**(**0, Number**(**inp.value**)**||0**)**;  
  }**)**;  
  localStorage.setItem**('**iqamahOffsets**'**, JSON.stringify**(**state.offsets**))**;  
  renderPrayers**()**;  
  alert**('تم** **حفظ** **إعدادات** **الإقامة** ✅**')**;  
}  
function fillOffsetInputs**()**{  
  document.querySelectorAll**('**[data-off]**')**.forEach**(**inp=>{  
    inp.value = state.offsets[inp.dataset.off] ?? 0;  
  }**)**;  
}  
  
/* ================= Prayer times ================= */  
async function fetchDay**(**offsetDays**)**{  
  const d = new Date**()**; d.setDate**(**d.getDate**()**+offsetDays**)**;  
  const date = `${String**(**d.getDate**())**.padStart**(**2,**'**0**')**}-${String**(**d.getMonth**()**+1**)**.padStart**(**2,**'**0**')**}-${d.getFullYear**()**}`;  
  const url = `https://api.aladhan.com/v1/timings/${date}?latitude=${state.lat}&longitude=${state.lon}&method=${state.method}`;  
  const res = await fetch**(**url**)**; const json = await res.json**()**;  
  return json.data;  
}  
async function fetchTimings**()**{  
  try{  
    const [today, tomorrow] = await Promise.all**(**[fetchDay**(**0**)**, fetchDay**(**1**)**]**)**;  
    state.timings = today.timings;  
    state.timingsTomorrow = tomorrow.timings;  
    // hijri  
    const hj = today.date.hijri;  
    $**('**hijriDate**')**.textContent = `${hj.day} ${hj.month.ar} ${hj.year} **هـ**`;  
    renderPrayers**()**;  
    updateCountdown**()**;  
  }catch**(**e**)**{  
    $**('**prayerGrid**')**.innerHTML = **'**<div class=**"**loading**"**>**تعذر** **تحميل** **المواقيت،** **تحقق** **من** **الاتصال**</div>**'**;  
  }  
}  
  
function getNextPrayer**()**{  
  if**(**!state.timings**)** return null;  
  const now = new Date**()**;  
  const nowMin = now.getHours**()***60 + now.getMinutes**()** + now.getSeconds**()**/60;  
  for**(**const key of OBLIGATORY**)**{  
    const m = toMin**(**cleanTime**(**state.timings[key]**))**;  
    if**(**m > nowMin**)** return {key, diff: m - nowMin};  
  }  
  const m = toMin**(**cleanTime**(**state.timingsTomorrow.Fajr**))** + 1440;  
  return {key:**'**Fajr**'**, diff: m - nowMin};  
}  
  
function renderPrayers**()**{  
  const grid = $**('**prayerGrid**')**;  
  if**(**!state.timings**)**{ return; }  
  const now = new Date**()**;  
  const nowMin = now.getHours**()***60 + now.getMinutes**()**;  
  const next = getNextPrayer**()**;  
  
  grid.innerHTML = PRAYERS.map**(**p=>{  
    const adhan = cleanTime**(**state.timings[p.key]**)**;  
    const adhanMin = toMin**(**adhan**)**;  
    const iqamahMin = adhanMin + **(**state.offsets[p.key]||0**)**;  
    const isNext = next && next.key===p.key;  
    const passed = adhanMin < nowMin;  
    const iqamahHtml = p.key!==**'**Sunrise**'**  
      ? `<div class=**"**prayer-iqamah**"**>**الإقامة** ${to12**(**fmt24**(**iqamahMin**))**}</div>`  
      : `<div class=**"**prayer-iqamah muted**"**>—</div>`;  
    return `  
      <div class=**"**prayer-card ${isNext?**'**next**'**:**''**} ${passed?**'**passed**'**:**''**}**"**>  
        ${isNext?**'**<div class=**"**badge**"**>**القادمة**</div>**'**:**''**}  
        <div class=**"**prayer-name**"**>${p.ar}</div>  
        <div class=**"**prayer-adhan**"**>${to12**(**adhan**)**}</div>  
        ${iqamahHtml}  
      </div>`;  
  }**)**.join**('')**;  
}  
  
function updateCountdown**()**{  
  const next = getNextPrayer**()**;  
  if**(**!next**)** return;  
  const p = PRAYERS.find**(**x=>x.key===next.key**)**;  
  $**('**nextPrayerName**')**.textContent = p.ar;  
  const totalSec = Math.max**(**0, Math.floor**(**next.diff*60**))**;  
  const h = Math.floor**(**totalSec/3600**)**;  
  const m = Math.floor**((**totalSec%3600**)**/60**)**;  
  const s = totalSec%60;  
  $**('**countdownTimer**')**.textContent =  
    `${String**(**h**)**.padStart**(**2,**'**0**')**}:${String**(**m**)**.padStart**(**2,**'**0**')**}:${String**(**s**)**.padStart**(**2,**'**0**')**}`;  
}  
  
/* ================= Location ================= */  
function useGeolocation**()**{  
  if**(**!navigator.geolocation**)**{ alert**('المتصفح** **لا** **يدعم** **تحديد** **الموقع')**; return; }  
  $**('**cityName**')**.textContent = **'جاري** **تحديد** **الموقع**...**'**;  
  navigator.geolocation.getCurrentPosition**(**async pos=>{  
    state.lat = pos.coords.latitude;  
    state.lon = pos.coords.longitude;  
    state.city = **'موقعك** **الحالي'**;  
    $**('**cityName**')**.textContent = **'موقعك** **الحالي'**;  
    await fetchTimings**()**;  
  }, err=>{  
    $**('**cityName**')**.textContent = state.city;  
    alert**('تعذر** **تحديد** **الموقع**: **'** + err.message**)**;  
  }, {enableHighAccuracy:true, timeout:10000}**)**;  
}  
  
async function searchCity**()**{  
  const q = $**('**cityInput**')**.value.trim**()**;  
  if**(**!q**)** return;  
  $**('**cityName**')**.textContent = **'جاري** **البحث**...**'**;  
  try{  
    const url = `[https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent**(**q**)**}&language=ar&count=1`](https://geocoding-api.open-meteo.com/v1/search?name=$%7BencodeURIComponent(q)%7D&language=ar&count=1%60);  
    const res = await fetch**(**url**)**; const data = await res.json**()**;  
    if**(**!data.results || !data.results.length**)**{  
      $**('**cityName**')**.textContent = state.city;  
      alert**('لم** **يتم** **العثور** **على** **المدينة')**; return;  
    }  
    const r = data.results[0];  
    state.lat = r.latitude; state.lon = r.longitude; state.city = r.name;  
    $**('**cityName**')**.textContent = r.name + **(**r.country ? **'** - **'** + r.country : **'')**;  
    $**('**cityInput**')**.value = **''**;  
    await fetchTimings**()**;  
  }catch**(**e**)**{  
    $**('**cityName**')**.textContent = state.city;  
    alert**('حدث** **خطأ** **في** **البحث')**;  
  }  
}  
  
/* ================= Quran ================= */  
async function loadSurahs**()**{  
  try{  
    const res = await fetch**('**https://api.alquran.cloud/v1/surah**')**;  
    const data = await res.json**()**;  
    const sel = $**('**surahSelect**')**;  
    sel.innerHTML = data.data.map**(**s=>{  
      const name = s.name.replace**('سُورَةُ** **'**,**'')**.replace**('سورة** **'**,**'')**.trim**()**;  
      return `<option value=**"**${s.number}**"**>${s.number}. ${name}</option>`;  
    }**)**.join**('')**;  
    loadSurah**(**1**)**;  
  }catch**(**e**)**{  
    $**('**quranText**')**.innerHTML = **'**<div class=**"**loading**"**>**تعذر** **تحميل** **السور**</div>**'**;  
  }  
}  
  
async function loadSurah**(**n**)**{  
  $**('**quranText**')**.innerHTML = **'**<div class=**"**loading**"**>**جاري** **تحميل** **السورة**...</div>**'**;  
  try{  
    const res = await fetch**(**`https://api.alquran.cloud/v1/surah/${n}/quran-uthmani`**)**;  
    const data = await res.json**()**;  
    const s = data.data;  
    $**('**quranTitle**')**.textContent = `${s.name} — **عدد** **الآيات**: ${s.numberOfAyahs}`;  
    $**('**quranText**')**.innerHTML = s.ayahs.map**(**a=>{  
      // remove bismillah from first ayah if not Fatiha **(**already included in text in uthmani sometimes**)**  
      return `<span class=**"**ayah**"**>${a.text} <span class=**"**ayah-num**"**>**﴿**${a.numberInSurah}**﴾**</span></span> `;  
    }**)**.join**('')**;  
    const audio = $**('**quranAudio**')**;  
    audio.src = `https://cdn.islamic.network/quran/audio-surah/128/ar.alafasy/${n}.mp3`;  
    audio.load**()**;  
  }catch**(**e**)**{  
    $**('**quranText**')**.innerHTML = **'**<div class=**"**loading**"**>**تعذر** **تحميل** **السورة**</div>**'**;  
  }  
}  
  
/* ================= Init ================= */  
async function init**()**{  
  loadOffsets**()**;  
  fillOffsetInputs**()**;  
  $**('**cityName**')**.textContent = state.city;  
  await fetchTimings**()**;  
  await loadSurahs**()**;  
  setInterval**(**updateCountdown, 1000**)**;  
  setInterval**(**renderPrayers, 60000**)**;  
}  
init**()**;  
</script>  
</body>  
</html>  
