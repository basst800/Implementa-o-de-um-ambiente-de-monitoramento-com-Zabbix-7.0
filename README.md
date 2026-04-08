# Implementa-o-de-um-ambiente-de-monitoramento-com-Zabbix-7.0
Este projeto demonstra a criação de um ambiente funcional de monitoramento utilizando o Zabbix Server, integrado a banco de dados e com coleta de métricas via agente.




# 🔐 Zabbix 7.0 Monitoring Lab (Ubuntu Server 24.04)

> Projeto completo de implementação de um ambiente de monitoramento com **Zabbix 7.0**, incluindo instalação, configuração e troubleshooting de erros reais.

---

## 📌 Sobre o Projeto

Este projeto demonstra a criação de um ambiente funcional de monitoramento utilizando o **Zabbix Server**, integrado a banco de dados e com coleta de métricas via agente.

Durante a implementação, diversos problemas reais foram encontrados e resolvidos, tornando este laboratório um excelente exemplo prático de **infraestrutura e troubleshooting**.

---

## 🧱 Arquitetura do Ambiente

* 🖥️ Servidor: Ubuntu Server 24.04 LTS
* 📊 Monitoramento: Zabbix 7.0
* 🗄️ Banco de dados: MariaDB / MySQL
* 🌐 Web: Apache + PHP
* 📡 Coleta: Zabbix Agent

---

## ⚙️ Instalação

### 🔹 1. Instalar pacotes

```bash
sudo apt update
sudo apt install zabbix-server-mysql zabbix-agent zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts -y
```

---

### 🔹 2. Criar banco de dados

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'SENHA';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
FLUSH PRIVILEGES;
```

---

### 🔹 3. Importar estrutura do banco

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```

---

### 🔹 4. Configurar o servidor

```bash
sudo nano /etc/zabbix/zabbix_server.conf
```

Editar:

```
DBPassword=SENHA
```

---

### 🔹 5. Iniciar serviços

```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
```

---

## 🚨 Problemas Encontrados e Soluções

### ❌ Erro: Dependência de pacotes

```
libldap-2.5-0 not installable
```

✔️ Solução: Atualizar repositórios e corrigir dependências.

---

### ❌ Erro: Acesso negado ao banco

```
ERROR 1045 (28000)
```

✔️ Solução: Corrigir usuário/senha e permissões no MySQL.

---

### ❌ Erro: Tabela users vazia

```
users table is empty
```

✔️ Solução: Reimportar o banco corretamente.

---

### ❌ Erro: Zabbix server não inicia corretamente

✔️ Solução:

* Verificar logs
* Corrigir `DBPassword`

---

### ❌ Erro: Porta 10051 não aberta

✔️ Solução:

```bash
ss -tulnp | grep 10051
```

Corrigir conexão com banco.

---

### ❌ Dashboard mostra "Server is not running"

✔️ Solução:

* Corrigir banco
* Ajustar host
* Garantir coleta de dados

---

## 🧪 Validação

```bash
systemctl status zabbix-server
systemctl status zabbix-agent
zabbix_get -s 127.0.0.1 -k system.hostname
ss -tulnp | grep 10051
```

---

## ✅ Resultado Final

* ✔️ Servidor Zabbix ativo
* ✔️ Porta 10051 escutando
* ✔️ Dashboard funcional
* ✔️ Coleta de métricas em tempo real
* ✔️ Host disponível (verde)

---

## 📊 Dashboard

📌 Exemplo de funcionamento:

* CPU monitorada
* Host disponível
* Métricas sendo coletadas
* Sem erros ativos

*(adicione aqui seus prints)*

---

## 🚀 Habilidades Demonstradas

* 🐧 Administração Linux
* 🗄️ Banco de dados (MySQL/MariaDB)
* 📡 Monitoramento com Zabbix
* 🔍 Troubleshooting avançado
* ⚙️ Configuração de serviços

---

## 📎 Possíveis Melhorias

* Monitorar múltiplos hosts
* Configurar alertas (Email/Telegram)
* Criar dashboards personalizados
* Monitoramento de serviços (HTTP, SSH, DB)

---

## 👨‍💻 Autor

**Edinaldo Nascimento**
Projeto prático de infraestrutura e monitoramento

---

## ⭐ Conclusão

Este laboratório demonstra a capacidade de implementar e solucionar problemas em um ambiente real de monitoramento, sendo altamente aplicável em ambientes corporativos de TI.
