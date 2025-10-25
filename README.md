# Rangkuman Materi Git

## 1. Pengertian Git

Git merupakan _Distributed Version Control System_ (DVCS) yang digunakan untuk melacak perubahan pada kode sumber, memfasilitasi kolaborasi, dan menjaga riwayat pengembangan perangkat lunak.

## 2. Konsep Dasar Git

- **Repository (Repo)**: Struktur penyimpanan yang berisi seluruh riwayat proyek.
- **Working Directory**: Folder lokal tempat developer melakukan perubahan file.
- **Staging Area**: Tempat file yang siap untuk di-_commit_.
- **Commit**: Penyimpanan snapshot perubahan ke dalam riwayat repo.

## 3. Alur Kerja Dasar Git

1. Mengubah file di Working Directory.
2. Menambahkan file ke Staging Area: `git add`
3. Melakukan commit ke repository: `git commit`

Perintah dasar:

```bash
git init
git add <file>
git commit -m "pesan commit"
```

## 4. Branching dan Merging

Branch memungkinkan pengembangan fitur secara terpisah tanpa mengganggu _main branch_.

Perintah terkait:

```bash
git branch <nama_branch>
git checkout <nama_branch>
git merge <nama_branch>
git branch -d <nama_branch>
```

## 5. Remote Repository

Remote repository seperti GitHub atau GitLab digunakan untuk kolaborasi pengembangan.

Perintah umum:

```bash
git clone <url>
git remote add origin <url>
git push origin <branch>
git pull origin <branch>
```

## 6. Perintah Penting Lainnya

- **Melihat status perubahan**:

```bash
git status
```

- **Melihat riwayat commit**:

```bash
git log
```

- **Membatalkan perubahan**:

```bash
git checkout <file>
git restore <file>
```

## 7. Konflik dalam Merge

Konflik terjadi ketika perubahan dari dua branch bertentangan. Developer harus melakukan resolusi konflik secara manual, kemudian melakukan commit ulang setelah konflik selesai diselesaikan.
