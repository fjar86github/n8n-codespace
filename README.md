# n8n-codespace
n8n dengan codespace free fulltime, jalankan perintah ini di termina
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
b) Buat file docker-compose.yml

Jalankan:

nano docker-compose.yml


Isi dengan:

version: '3.1'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - 5678:5678
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=admin123
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=${CODESPACE_NAME}-5678.app.github.dev
      - GENERIC_TIMEZONE=Asia/Jakarta
    volumes:
      - .n8n:/home/node/.n8n


Simpan (Ctrl+O, Enter, Ctrl+X).

🚀 5. Jalankan n8n

Jalankan perintah:

docker-compose up -d


Tunggu sekitar 30–60 detik.

🌐 6. Akses n8n dari Browser

Klik Ports di bawah Codespace (ikon “plug”).

Pastikan port 5678 terbuka.

Klik kanan pada port 5678 → Open in Browser.

➡️ Maka akan muncul tampilan n8n login.

Login dengan:

Username: admin
Password: admin123


🎉 Sekarang n8n kamu aktif di GitHub Codespaces dan bisa dijalankan 24/7 (selama Codespace aktif).
