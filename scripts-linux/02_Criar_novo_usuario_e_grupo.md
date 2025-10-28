No terminal, execute o comando a seguir para criar um novo usuário chamado `julia`:
```bash
sudo adduser julia
```
Serão pedidas algumas informações. Informe uma senha para esse usuário. As demais informações são opcionais.
Verifique se o usuário foi criado com sucesso, listando os usuários do sistema, com o comando:
```bash
cat /etc/passwd
```
Isso mostrará o novo usuário na lista.
Crie um novo grupo com o comando:
```bash
sudo groupadd devs
```
Verifique se o novo grupo foi criado com sucesso com o comando:
```bash
getent group devs
```

Adicione o novo usuário `julia` ao grupo `devs` usando o comando:
```bash
sudo usermod -aG devs julia
```
Verifique se o usuário foi adicionado com sucesso, rodando o comando:
```bash
getent group devs
```
Vá para o diretório `home` do seu usuário e altere o grupo para `devs`:
```bash
sudo chown -R :devs /home/SEU-USUARIO
```
Lembre-se de substituir `SEU-USUARIO`, pelo nome do seu usuário no seu sistema Linux.
Para verificar se a alteração de grupo deu certo, rode o comando:
```bash
ls -ld
```
Altere para o usuário `julia`, usando o comando:
```bash
su - julia
```
Informe a senha que você utilizou para criar esse usuário.
Entre na pasta do script com o comando:
```bash
cd /home/SEU-USUARIO/scripts-linux
```

