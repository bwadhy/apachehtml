
# 🚀 Deploy de Servidor Web Apache em EC2 (AWS)

Este projeto demonstra o provisionamento de uma instância EC2 na AWS com Amazon Linux e a configuração de um servidor web Apache servindo uma página HTML estática.

---

## 📌 Objetivo

- Criar uma instância EC2 na AWS
- Instalar e configurar o Apache HTTP Server
- Hospedar uma página HTML customizada
- Configurar Security Group para acesso público via HTTP

---

## 🧰 Tecnologias utilizadas

- AWS EC2
- Amazon Linux 2023
- Apache HTTP Server (httpd)
- Security Groups (AWS VPC)
- HTML/CSS básico

---

## ⚙️ Arquitetura

- EC2 com IP público
- Apache rodando na porta 80
- Security Group liberando tráfego HTTP (80) para internet

---

## 🖥️ Passo a passo da implementação

### 1. Criação da instância EC2
Instância criada na AWS com Amazon Linux 2023.

📸 *Print do Security Group configurado*  
![sg](https://github.com/user-attachments/assets/3404ed10-a2c4-4bb3-a320-06a0fddc0864)


---

### 2. Instalação do Apache e criação do site

![ec2](https://github.com/user-attachments/assets/72c54d15-d4a1-43e3-8186-dbe8a929a2da)


Conectado via SSH, foi executado:

*bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

Em seguida, foi configurado o diretório raiz do Apache e criada uma página HTML customizada:
# Set permissions for Apache root directory
chown -R ec2-user:ec2-user /var/www/html
# Create a custom index.html page
cat <<EOF > /var/www/html/index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Welcome to My Custom Apache Server</title>
<style>
body {
font-family: Arial, sans-serif;
background-color: #f4f4f4;
text-align: center;
padding: 50px;
}
.container {
background: white;
padding: 20px;
border-radius: 10px;
box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
display: inline-block;
}
h1 {
color: #333;
}
p {
color: #666;
}
</style>
</head>
<body>
<div class="container">
<h1>Welcome to My Custom Apache Web Server!</h1>
<p>Hosted on an Amazon Linux 2023 EC2 Instance.</p>
<p>This page was deployed automatically using AWS User Data.</p>
</div>
</body>
</html>
EOF

Servidor criado e acessado pelo navegador
![navegador](https://github.com/user-attachments/assets/313bdbe2-698a-4375-9124-760edef3ce08)



