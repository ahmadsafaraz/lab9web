# Struktur direktory seperti berikut

<img width="545" height="685" alt="image" src="https://github.com/user-attachments/assets/0b2ab71c-3eae-4598-97a1-9c7108cecda2" />



# Halaman Dashboard
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c5b2e76a-75b8-48dd-8fca-9d40bbf36ac8" />

```
<?php
// views/dashboard.php
?>
<div class="container">
    <h2>Selamat Datang di Halaman Dashboard</h2>
    <p>Ini adalah halaman utama dari aplikasi modular data barang.</p>
    <p>Silakan navigasi ke <a href="index.php?page=user/list">Data Barang</a> untuk melihat, menambah, mengubah, dan menghapus data.</p>
</div>
```


# Data Barang
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f8a74f9b-2dbf-4ba7-b597-51099425084c" />

```
<?php
// File ini dimuat setelah header.php dan memiliki akses ke $conn (dari database.php)

// Query untuk menampilkan data
$sql = 'SELECT * FROM data_barang ORDER BY id_barang DESC';
$result = mysqli_query($conn, $sql);

// Pastikan file ini hanya memuat KONTEN UTAMA, bukan tag <html>, <head>, <body>.
?>

<div class="container">
    <h1>Data Barang</h1>

    <p><a href="index.php?page=user/add">Tambah Barang</a></p>

    <div class="main">
        <table>
            <tr>
                <th>Gambar</th>
                <th>Nama Barang</th>
                <th>Katagori</th>
                <th>Harga Jual</th>
                <th>Harga Beli</th>
                <th>Stok</th>
                <th>Aksi</th>
            </tr>
            <?php if($result && mysqli_num_rows($result) > 0): ?>
                <?php while($row = mysqli_fetch_array($result)): ?>
                <tr>
                    <td>
                        <?php if (!empty($row['gambar'])): ?>
                            <img src="<?= $row['gambar'];?>" alt="<?= htmlspecialchars($row['nama']);?>" width="60">
                        <?php else: ?>
                            (No Image)
                        <?php endif; ?>
                    </td>
                    <td><?= htmlspecialchars($row['nama']);?></td>
                    <td><?= htmlspecialchars($row['kategori']);?></td>
                    <td><?= htmlspecialchars($row['harga_beli']);?></td>
                    <td><?= htmlspecialchars($row['harga_jual']);?></td>
                    <td><?= htmlspecialchars($row['stok']);?></td>
                    <td>
                        <a href="index.php?page=user/add&id=<?= $row['id_barang'];?>">Ubah</a> |
                        <a href="modules/user/hapus.php?id=<?= $row['id_barang'];?>" onclick="return confirm('Yakin akan menghapus data?');">Hapus</a>
                    </td>
                </tr>
                <?php endwhile; else: ?>
                <tr>
                    <td colspan="7">Belum ada data</td>
                </tr>
            <?php endif; ?>
        </table>
    </div>
</div>
```


di taro di `list.php` yang akan menampilkan barang apa saja yang ada 


# Tambah Barang
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b0296b2-bef4-4b0f-9b30-d206916fb98d" />

```
<?php
// modules/user/add.php
// File ini menangani logika dan form untuk Tambah dan Ubah data barang

$data = [
    'id_barang' => '', 
    'nama' => '', 
    'kategori' => 'Elektronik', 
    'harga_jual' => '', 
    'harga_beli' => '', 
    'stok' => '', 
    'gambar' => ''
];
$is_edit = false;
$page_title = 'Tambah Barang';

// 1. Logika EDIT (Mengambil Data Lama jika ada ID)
if (isset($_GET['id']) && $_GET['id'] != '') {
    $id = filter_input(INPUT_GET, 'id', FILTER_SANITIZE_NUMBER_INT);
    
    $sql = "SELECT * FROM data_barang WHERE id_barang = ?";
    $stmt = mysqli_prepare($conn, $sql);

    if ($stmt) {
        mysqli_stmt_bind_param($stmt, 'i', $id);
        mysqli_stmt_execute($stmt);
        $result = mysqli_stmt_get_result($stmt);
        
        if ($result && mysqli_num_rows($result) > 0) {
            $data = mysqli_fetch_array($result, MYSQLI_ASSOC);
            $is_edit = true;
            $page_title = 'Ubah Barang';
        }
        mysqli_stmt_close($stmt);
    }
}

// 2. Logika SIMPAN/UPDATE (POST Request)
if (isset($_POST['submit'])) {
    // Ambil dan sanitasi input
    $id_barang  = filter_input(INPUT_POST, 'id_barang', FILTER_SANITIZE_NUMBER_INT);
    $nama       = filter_input(INPUT_POST, 'nama', FILTER_SANITIZE_SPECIAL_CHARS);
    $kategori   = filter_input(INPUT_POST, 'kategori', FILTER_SANITIZE_SPECIAL_CHARS);
    $harga_jual = filter_input(INPUT_POST, 'harga_jual', FILTER_SANITIZE_NUMBER_FLOAT, FILTER_FLAG_ALLOW_FRACTION);
    $harga_beli = filter_input(INPUT_POST, 'harga_beli', FILTER_SANITIZE_NUMBER_FLOAT, FILTER_FLAG_ALLOW_FRACTION);
    $stok       = filter_input(INPUT_POST, 'stok', FILTER_SANITIZE_NUMBER_INT);
    $gambar_lama = filter_input(INPUT_POST, 'gambar_lama', FILTER_SANITIZE_SPECIAL_CHARS);
    
    $is_update = ($id_barang != '');
    $gambar_baru = $gambar_lama; 
    
    $file_gambar = $_FILES['file_gambar'];

    // 2a. Upload file gambar jika ada
    if ($file_gambar['error'] === UPLOAD_ERR_OK) {
        $allowed_types = ['image/jpeg', 'image/png', 'image/gif'];
        if (in_array($file_gambar['type'], $allowed_types)) {
            $filename = uniqid() . '_' . str_replace(' ', '_', $file_gambar['name']);
            // Penting: Path harus relatif terhadap root project atau disesuaikan dengan file yang mengeksekusi (index.php)
            $destination = __DIR__ . '/../../gambar/' . $filename; 
            $upload_dir = __DIR__ . '/../../gambar/';
            
            if (!is_dir($upload_dir)) { mkdir($upload_dir, 0777, true); }

            if (move_uploaded_file($file_gambar['tmp_name'], $destination)) {
                $gambar_baru = 'gambar/' . $filename;
                // Hapus gambar lama
                if ($is_update && !empty($gambar_lama) && file_exists($gambar_lama)) {
                    @unlink($gambar_lama); // Gunakan @ untuk suppress error jika gagal hapus
                }
            } else {
                die('Error: Gagal mengupload file gambar.');
            }
        } else {
            die('Error: Tipe file gambar tidak diizinkan. Hanya JPEG, PNG, dan GIF.');
        }
    }

    // 2b. Query SIMPAN atau UPDATE
    if ($is_update) {
        $sql = "UPDATE data_barang SET 
                    nama = ?, kategori = ?, harga_jual = ?, harga_beli = ?, stok = ?, gambar = ?
                WHERE id_barang = ?";
        $stmt = mysqli_prepare($conn, $sql);
        mysqli_stmt_bind_param($stmt, 'ssddisi', $nama, $kategori, $harga_jual, $harga_beli, $stok, $gambar_baru, $id_barang);
    } else {
        $sql = "INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar) 
                VALUES (?, ?, ?, ?, ?, ?)";
        $stmt = mysqli_prepare($conn, $sql);
        mysqli_stmt_bind_param($stmt, 'ssddis', $nama, $kategori, $harga_jual, $harga_beli, $stok, $gambar_baru);
    }
    
    if (mysqli_stmt_execute($stmt)) {
        mysqli_stmt_close($stmt);
        // Redirect ke halaman daftar barang setelah berhasil
        header('Location: index.php?page=user/list&status=sukses_simpan');
        exit;
    } else {
        die('Error saat menyimpan data: ' . mysqli_stmt_error($stmt));
    }
}

// Fungsi helper untuk selected option (jika menggunakan HTML biasa di bawah)
function is_select($value, $selected) {
    return ($value == $selected) ? 'selected="selected"' : '';
}
?>

<div class="container">
    <h1><?= $page_title ?></h1>

    <form action="index.php?page=user/add<?php echo $is_edit ? '&id=' . htmlspecialchars($data['id_barang']) : ''; ?>" 
          method="post" enctype="multipart/form-data">
        
        <div class="input">
            <label>Nama Barang</label>
            <input type="text" name="nama" value="<?php echo htmlspecialchars($data['nama']); ?>" required>
        </div>

        <div class="input">
            <label>Kategori</label>
            <select name="kategori">
                <option value="Komputer"   <?php echo is_select('Komputer', $data['kategori']); ?>>Komputer</option>
                <option value="Elektronik" <?php echo is_select('Elektronik', $data['kategori']); ?>>Elektronik</option>
                <option value="Hand Phone" <?php echo is_select('Hand Phone', $data['kategori']); ?>>Hand Phone</option>
            </select>
        </div>

        <div class="input">
            <label>Harga Jual</label>
            <input type="text" name="harga_jual" value="<?php echo htmlspecialchars($data['harga_jual']); ?>" required>
        </div>

        <div class="input">
            <label>Harga Beli</label>
            <input type="text" name="harga_beli" value="<?php echo htmlspecialchars($data['harga_beli']); ?>" required>
        </div>

        <div class="input">
            <label>Stok</label>
            <input type="text" name="stok" value="<?php echo htmlspecialchars($data['stok']); ?>" required>
        </div>
        
        <?php if ($is_edit): ?>
            <div class="input">
                <label>Gambar Saat Ini</label>
                <?php if (!empty($data['gambar'])): ?>
                    <img src="<?php echo htmlspecialchars($data['gambar']); ?>" width="100">
                <?php else: ?>
                    <span>(Tidak ada gambar)</span>
                <?php endif; ?>
            </div>
        <?php endif; ?>

        <div class="input">
            <label>File Gambar Baru</label>
            <input type="file" name="file_gambar">
        </div>

        <div class="submit">
            <input type="hidden" name="id_barang" value="<?php echo htmlspecialchars($data['id_barang']); ?>">
            <input type="hidden" name="gambar_lama" value="<?php echo htmlspecialchars($data['gambar']); ?>">
            
            <input type="submit" name="submit" value="Simpan">
        </div>

    </form>
</div>

<style>
/* CSS di file modules/user/add.php agar form terlihat rapi */
.container {
    width: 600px;
    margin: 20px auto;
    font-family: Arial;
}

h1 {
    font-size: 28px;
    border-bottom: 1px solid #ccc;
    padding-bottom: 10px;
}

.input {
    margin-bottom: 15px;
}

label {
    display: inline-block;
    width: 120px;
}

input[type="text"], select {
    width: 250px;
    padding: 5px;
}

.submit input {
    background: blue;
    color: white;
    padding: 8px 15px;
    border: none;
    cursor: pointer;
    margin-left: 120px;
}
</style>
```

di taruh di file `modules/user/add.php` mengisi form barang yang akan di tambahkan, barang yang akan ditambahkan akan masuk ke dalam data barang atau list







