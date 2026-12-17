
<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شادی کا دعوت نامہ</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#210b0b;color:#fff4d2;
 font-family:Tahoma,Arial,sans-serif;text-align:center;
}
#gate{
 min-height:100vh;display:flex;align-items:center;
 justify-content:center;flex-direction:column;
 background:radial-gradient(#793b20,#170606);
 padding:20px;
}
.door{
 width:min(85vw,350px);height:500px;max-height:70vh;
 border:12px ridge #d6a642;border-radius:160px 160px 8px 8px;
 background:linear-gradient(90deg,#4b170b,#9b531e,#4b170b);
 box-shadow:0 0 35px #e3b44e;
 display:flex;align-items:center;justify-content:center;
 position:relative;transition:transform 1.5s;
}
.door:before{
 content:"";position:absolute;inset:15px;
 border:3px double #e9c66b;border-radius:145px 145px 5px 5px;
}
.handle{
 position:absolute;left:25px;top:52%;
 width:25px;height:25px;border-radius:50%;
 background:radial-gradient(#fff2a5,#a76a15);
 box-shadow:0 0 15px gold;z-index:2;
}
.door.open{transform:perspective(900px) rotateY(-100deg);transform-origin:right}
#inside{display:none;padding:25px 15px 50px}
.card{
 max-width:600px;margin:auto;padding:28px 18px;
 border:4px double #d6aa51;border-radius:20px;
 background:linear-gradient(#4a1717,#210b0b);
 box-shadow:0 0 25px #bd873b;
}
h1{color:#f6d77d;font-size:34px}
h2{color:#f4d28a}
.gold{color:#f6d77d}
.event{
 background:#fff0d5;color:#4a1b12;
 padding:13px;margin:12px 0;border-radius:12px;
 font-weight:bold;line-height:2;
}
#scratch{
 margin:20px auto;padding:22px;
 background:#b98b37;color:#2c1009;
 border-radius:12px;font-size:27px;font-weight:bold;
 border:3px dashed #fff0b0;
}
button{
 padding:13px 24px;border:0;border-radius:30px;
 background:#e8bd62;color:#35140a;
 font-size:17px;font-weight:bold;cursor:pointer;
 margin:10px;
}
</style>
</head>
<body>

<section id="gate">
 <h2>آپ کو ایک خوبصورت دعوت کا انتظار ہے</h2>
 <div class="door" id="door">
  <div class="handle" onclick="openDoor()"></div>
  <div style="z-index:1;color:#ffe5a0;font-size:25px">
   ✨ خوش آمدید ✨
  </div>
 </div>
 <p>سنہری ہینڈل کو دبائیں اور دروازہ کھولیں</p>
 <button onclick="openDoor()">دروازہ کھولیں 🚪</button>
</section>

<main id="inside">
 <div class="card">
  <div class="gold">بسم اللہ الرحمٰن الرحیم</div>
  <h1>دعوتِ ولیمہ و شادی</h1>
  <p>نہایت خوشی کے ساتھ آپ کو ہماری خوشیوں میں شرکت کی دعوت دی جاتی ہے۔</p>

  <h2>💍 دولہے کا نام</h2>
  <div id="scratch">یہاں انگلی سے نام ظاہر کریں</div>
  <button onclick="reveal()">نام ظاہر کریں ✨</button>

  <p>فرزندِ</p>
  <h2>محمد اشرف</h2>

  <div class="event">🌸 گانا بندی<br>17 دسمبر 2026</div>
  <div class="event">🌿 مہندی<br>18 دسمبر 2026</div>
  <div class="event">👑 بارات<br>19 دسمبر 2026</div>
  <div class="event">🤍 ولیمہ<br>20 دسمبر 2026</div>

  <h2>📍 مقامِ تقریب</h2>
  <p>گلاب علی روڈ، نزد کشمیر پمپ</p>

  <h2>انتظامیہ</h2>
  <p>محمد اشرف<br>محمد وقاص<br>محمد سرفراز<br>محمد علی رضا</p>

  <h2>رابطہ</h2>
  <p dir="ltr">محمد وقاص: 0302 9493311</p>

  <div class="event">
   <h3>قرآنی پیغام</h3>
   وَمِنْ آيَاتِهِ أَنْ خَلَقَ لَكُم مِّنْ
   أَنفُسِكُمْ أَزْوَاجًا لِّتَسْكُنُوا إِلَيْهَا
   <p>اور اس کی نشانیوں میں سے ہے کہ اس نے تمہارے لیے تم ہی میں سے جوڑے بنائے تاکہ تم ان سے سکون حاصل کرو۔</p>
   <b>سورۃ الروم: 21</b>
  </div>
  <h2 class="gold">آپ کی آمد ہمارے لیے باعثِ مسرت ہوگی ❤️</h2>
 </div>
</main>

<script>
function openDoor(){
 const door=document.getElementById('door');
 door.classList.add('open');
 setTimeout(()=>{
  document.getElementById('gate').style.display='none';
  document.getElementById('inside').style.display='block';
 },1400);
}
function reveal(){
 document.getElementById('scratch').innerText='محمد الیاس';
}
</script>
</body>
</html>
