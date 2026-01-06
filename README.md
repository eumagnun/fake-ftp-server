# 📂 Servidor FTP Local para Testes (Python)

Este documento descreve como subir rapidamente um servidor FTP local utilizando a biblioteca `pyftpdlib` do Python. Isso é útil para testar funcionalidades de upload e download, mockar integrações ou debugar conexões sem a necessidade de instalar softwares pesados.

## 📋 Pré-requisitos

* **Python 3.x** instalado.
* Gerenciador de pacotes **pip**.

## 🚀 Instalação

A biblioteca `pyftpdlib` não vem na biblioteca padrão do Python, portanto é necessário instalá-la:

```bash
pip install pyftpdlib

```

## 🛠️ Como Executar

Abra o terminal na pasta que você deseja servir (esta pasta será a "raiz" do FTP) e execute:

```bash
python -m pyftpdlib -w --user=myuser --password=mypassword -p 2121

```

### Entendendo os Parâmetros:

* `-m pyftpdlib`: Executa o módulo da biblioteca como um script.
* `-w`: Habilita permissão de **escrita** (Write). Sem isso, o servidor será apenas leitura.
* `--user=myuser`: Define o nome de usuário.
* `--password=mypassword`: Define a senha.
* `-p 2121`: Define a porta (evita conflitos de permissão com a porta padrão 21).

## 📡 Como Acessar

**1. Via Terminal:**

```bash
ftp -P 2121 localhost
# Insira usuário e senha quando solicitado

```

**2. Via URL (Browser/Explorer):**
`ftp://myuser:mypassword@localhost:2121`

**3. Snippet de Teste (Python):**

```python
from ftplib import FTP

ftp = FTP()
ftp.connect("localhost", 2121)
ftp.login("myuser", "mypassword")
print(ftp.nlst()) # Lista arquivos da pasta
ftp.quit()

```

## ⚠️ Segurança

> **Atenção:** Este servidor é destinado **exclusivamente para desenvolvimento local**. As credenciais trafegam em texto plano e não há recursos avançados de segurança ativos.
