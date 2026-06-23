# Nginx Evolution API Proxy Config 🌐

Configurar um proxy reverso para a Evolution API não é tão simples quanto parece. Se você usar as configurações padrões do Nginx, as requisições de **WebSocket** que mantêm o WhatsApp Web conectado vão falhar, e suas instâncias ficarão desconectando sozinhas.

Este repositório contém a configuração **testada em produção e à prova de quedas** para colocar sua API atrás do Nginx com SSL (HTTPS).

## 🛠️ Como usar

1. Crie o arquivo no seu servidor:
   ```bash
   sudo nano /etc/nginx/sites-available/evolution-api
   ```
2. Cole o conteúdo do arquivo `evolution-api.conf` disponibilizado aqui.
3. Troque `api.seusite.com` para o seu subdomínio real.
4. Salve e crie o link simbólico:
   ```bash
   sudo ln -s /etc/nginx/sites-available/evolution-api /etc/nginx/sites-enabled/
   ```
5. Reinicie o Nginx e aplique o SSL:
   ```bash
   sudo systemctl restart nginx
   sudo certbot --nginx -d api.seusite.com
   ```

Pronto! Agora sua API está com HTTPS e com o WebSocket perfeitamente alinhado.
