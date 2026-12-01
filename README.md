# Product CRUD — Frontend

Página em HTML, CSS e JavaScript puro para cadastrar, editar e apagar produtos (name, description e price).
Ela é servida pelo **Apache** numa instância EC2 e conversa com o [backend](https://github.com/camvlira/supabaseBackend), que roda em **outra** instância.

---

## Antes de tudo: trocar o IP do backend

O IP público da instância do backend **muda toda vez que ela é parada e ligada**.
Por isso, sempre que ligar as instâncias, troque o IP no início do `app.js`:

```javascript
const BACKEND_IP = 'COLOQUE_AQUI_O_IP_PUBLICO_DO_BACKEND'; // <- colocar aqui o IP público ATUAL do backend
```

Faça essa troca **pelo GitHub** (editar o `app.js` e dar commit), e depois rode o `git pull` na instância (passo 3).

Para descobrir o IP de qualquer instância, rode dentro dela:

```bash
curl http://checkip.amazonaws.com
```

Ou veja o campo **Public IPv4 address** no painel do EC2.

---

## 1. Primeira instalação (só uma vez)

```bash
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
cd /var/www/html
sudo git clone https://github.com/camvlira/supabaseFrontend.git
```

O `enable` faz o Apache ligar sozinho sempre que a instância iniciar.

## 2. Abrir o site

```
http://IP_DO_FRONT/supabaseFrontend/
```

- Use `http://`, não `https://`.
- Aperte **Ctrl + F5** para não ver a versão antiga guardada pelo navegador.
- O front **não precisa de `node`**: o Apache entrega os arquivos e o `app.js` roda no navegador.

## 3. Atualizar depois de mudar algo no GitHub

```bash
sudo su
cd /var/www/html/supabaseFrontend
git pull
```

Se o `git pull` reclamar de *"Your local changes would be overwritten"*, alguém editou o arquivo direto no servidor. Descarte e puxe de novo:

```bash
git checkout -- app.js
git pull
```

## Comandos úteis

```bash
sudo systemctl status httpd    # ver se o Apache está ligado (aperte q para sair)
sudo systemctl start httpd     # ligar o Apache
```

---

## Mensagens na tela

| Mensagem | O que significa |
|---|---|
| `CONNECTION_LOST` | O backend está desligado ou o `BACKEND_IP` está errado. |
| `NO_PRODUCTS` | Conectou, mas a tabela está vazia. |
| `duplicate key value violates unique constraint "products_pkey"` | Problema no contador de id do Supabase. Veja o README do backend. |
