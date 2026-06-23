<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Голосування</title>
</head>
<body>

<h2>Яке фото краще?</h2>

<div>
    <img src="photo1.jpg" width="250"><br>
    <button onclick="vote(1)">За це 👍</button>
</div>

<br><br>

<div>
    <img src="photo2.jpg" width="250"><br>
    <button onclick="vote(2)">За це 👍</button>
</div>

<h3>Результат:</h3>
<p>Фото 1: <span id="count1">0</span></p>
<p>Фото 2: <span id="count2">0</span></p>

<script>
let count1 = localStorage.getItem("count1") || 0;
let count2 = localStorage.getItem("count2") || 0;

document.getElementById("count1").innerText = count1;
document.getElementById("count2").innerText = count2;

function vote(photo) {
    if (localStorage.getItem("voted")) {
        alert("Ти вже голосував 😎");
        return;
    }

    if (photo === 1) {
        count1++;
        localStorage.setItem("count1", count1);
    } else {
        count2++;
        localStorage.setItem("count2", count2);
    }

    localStorage.setItem("voted", "true");

    document.getElementById("count1").innerText = count1;
    document.getElementById("count2").innerText = count2;
}
</script>

</body>
</html>
