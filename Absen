<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Aplikasi Absen Harian</title>
<style>
body{
  font-family: Arial;
  background:#f2f2f2;
  text-align:center;
}
.container{
  max-width:600px;
  margin:auto;
  background:white;
  padding:15px;
  border-radius:10px;
}
input, select, button{
  padding:10px;
  margin:5px;
  width:90%;
  max-width:300px;
}
table{
  width:100%;
  border-collapse:collapse;
  margin-top:15px;
}
th, td{
  border:1px solid #ddd;
  padding:8px;
}
th{
  background:#007BFF;
  color:white;
}
.summary{
  margin-top:10px;
  font-weight:bold;
}
</style>
</head>

<body>

<div class="container">
<h2>Absen Anggota Harian</h2>
<p id="tanggal"></p>

<input type="text" id="nama" placeholder="Masukkan Nama">
<br>
<select id="status">
  <option value="Hadir">Hadir</option>
  <option value="Tidak Hadir">Tidak Hadir</option>
</select>
<br>

<button onclick="tambahAbsen()">Simpan</button>
<button onclick="exportCSV()">Export CSV</button>
<button onclick="hapusData()">Hapus Semua</button>

<div class="summary">
  Hadir: <span id="totalHadir">0</span> |
  Tidak Hadir: <span id="totalTidak">0</span>
</div>

<table>
<thead>
<tr>
<th>Nama</th>
<th>Status</th>
<th>Tanggal</th>
</tr>
</thead>
<tbody id="tabelAbsen"></tbody>
</table>
</div>

<script>
let today = new Date().toLocaleDateString();
document.getElementById("tanggal").innerText = "Tanggal: " + today;

let data = JSON.parse(localStorage.getItem("absenData")) || [];

function tampilkan(){
  let tabel = document.getElementById("tabelAbsen");
  tabel.innerHTML = "";

  let hadir = 0;
  let tidak = 0;

  data.forEach(item=>{
    if(item.tanggal === today){
      let row = `<tr>
        <td>${item.nama}</td>
        <td>${item.status}</td>
        <td>${item.tanggal}</td>
      </tr>`;
      tabel.innerHTML += row;

      if(item.status === "Hadir") hadir++;
      else tidak++;
    }
  });

  document.getElementById("totalHadir").innerText = hadir;
  document.getElementById("totalTidak").innerText = tidak;
}

function tambahAbsen(){
  let nama = document.getElementById("nama").value;
  let status = document.getElementById("status").value;

  if(nama === ""){
    alert("Nama tidak boleh kosong!");
    return;
  }

  data.push({
    nama: nama,
    status: status,
    tanggal: today
  });

  localStorage.setItem("absenData", JSON.stringify(data));
  document.getElementById("nama").value = "";
  tampilkan();
}

function hapusData(){
  if(confirm("Yakin ingin menghapus semua data?")){
    localStorage.removeItem("absenData");
    data = [];
    tampilkan();
  }
}

function exportCSV(){
  let csv = "Nama,Status,Tanggal\n";
  data.forEach(item=>{
    if(item.tanggal === today){
      csv += `${item.nama},${item.status},${item.tanggal}\n`;
    }
  });

  let blob = new Blob([csv], {type:"text/csv"});
  let link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = "Absen_"+today+".csv";
  link.click();
}

tampilkan();
</script>

</body>
</html>
