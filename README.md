[index (3).html](https://github.com/user-attachments/files/28099974/index.3.html)

<!DOCTYPE html>
<html lang="fa">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>رستورانت بزرگ</title>

<style>

body{
  margin:0;
  font-family:Arial;
  background:#0f172a;
  color:white;
}

header{
  background:#1e293b;
  padding:20px;
  text-align:center;
}

header h1{
  color:#38bdf8;
  font-size:50px;
}

nav{
  margin-top:15px;
}

nav a{
  color:white;
  text-decoration:none;
  margin:15px;
  font-size:22px;
}

.hero{
  text-align:center;
  padding:80px 20px;
}

.hero h2{
  font-size:45px;
  color:#38bdf8;
}

.hero p{
  font-size:24px;
}

button{
  background:#38bdf8;
  color:white;
  border:none;
  padding:15px 35px;
  font-size:20px;
  border-radius:10px;
  cursor:pointer;
}

button:hover{
  background:#0ea5e9;
}

.menu{
  padding:50px 20px;
  text-align:center;
}

.menu h2{
  font-size:40px;
  margin-bottom:40px;
}

.container{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
  gap:20px;
}

.food{
  background:#1e293b;
  width:300px;
  border-radius:15px;
  overflow:hidden;
  padding-bottom:20px;
}

.food img{
  width:100%;
  height:200px;
  object-fit:cover;
}

.food h3{
  color:#38bdf8;
  font-size:28px;
}

.food p{
  font-size:20px;
}

footer{
  background:#1e293b;
  text-align:center;
  padding:20px;
  margin-top:50px;
}

</style>
</head>

<body>

<header>

<h1>رستورانت خوشمزه</h1>

<nav>
  <a href="#">خانه</a>
  <a href="#menu">منو</a>
  <a href="#contact">تماس</a>
</nav>

</header>

<section class="hero">

<h2>به بهترین رستورانت خوش آمدید</h2>

<p>غذاهای خوشمزه و نوشیدنی‌های عالی</p>

<button onclick="orderFood()">
سفارش غذا
</button>

</section>

<section class="menu" id="menu">

<h2>منوی کامل رستورانت</h2>

<div class="container">

<!-- غذاها -->

<div class="food">
<img src="https://images.unsplash.com/photo-1513104890138-7c749659a591">
<h3>پیتزا</h3>
<p>300 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd">
<h3>برگر</h3>
<p>250 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1544025162-d76694265947">
<h3>کباب</h3>
<p>400 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d">
<h3>بریانی</h3>
<p>350 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1550547660-d9450f859349">
<h3>هات داگ</h3>
<p>200 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1601050690597-df0568f70950">
<h3>چپس</h3>
<p>150 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1547592180-85f173990554">
<h3>پاستا</h3>
<p>320 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38">
<h3>پیتزا سبزیجات</h3>
<p>310 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092">
<h3>استیک</h3>
<p>500 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1559847844-d721426d6edc">
<h3>ساندویچ</h3>
<p>180 افغانی</p>
</div>

<!-- نوشیدنی ها -->

<div class="food">
<img src="https://images.unsplash.com/photo-1544145945-f90425340c7e">
<h3>کوکاکولا</h3>
<p>80 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd">
<h3>آب پرتقال</h3>
<p>120 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1497534446932-c925b458314e">
<h3>قهوه</h3>
<p>100 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1515823064-d6e0c04616a7">
<h3>چای</h3>
<p>60 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd">
<h3>جوس انار</h3>
<p>130 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1622483767028-3f66f32aef97">
<h3>شیک شکلات</h3>
<p>170 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1577805947697-89e18249d767">
<h3>لیموناد</h3>
<p>90 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e">
<h3>آیس کریم</h3>
<p>140 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1464306076886-da185f6a9d05">
<h3>موهیتو</h3>
<p>160 افغانی</p>
</div>

<div class="food">
<img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836">
<h3>نوشابه انرژی</h3>
<p>110 افغانی</p>
</div>

</div>

</section>

<footer id="contact">

<h2>تماس با ما</h2>

<p>شماره تماس: 0700000000</p>

<p>آدرس: کابل افغانستان</p>

</footer>

<script>

function orderFood(){
  alert("سفارش شما ثبت شد");
}

</script>

</body>
</html>
