Em seu diretório `home`, execute o comando a seguir:
```bash
find myapp/logs/ -name "*.log"
```
Esse comando exibirá no terminal o nome de todos os arquivos que terminam com a extensão `.log`.
Em seguida, vá para a pasta do script com os comandos:
```bash
cd 
cd scripts-linux
```
Abra o script com o editor de texto vim:
```bash
vim processamento-logs.sh
```
Habilite a edição do arquivo, colocando o editor no modo de inserção clicando na tecla `i`.
Adicione no script o comando `find` utilizado anteriormente e altere o caminho da pasta pela variável que armazena o caminho para esse diretório:
```bash
find $LOG_DIR -name "*.log" 
```
No script, redirecione a saída desse comando para um laço de repetição `while`. Esse laço deve definir o `IFS` como vazio, além de ler e salvar cada entrada do comando anterior em uma variável chamada `arquivo`.
Lembre-se de adicionar a opção `-print0` no comando `find`, para que o delimitador `\0` seja utilizado. Adicione um `echo` dentro do laço de repetição para exibir o nome dos arquivos encontrados:
```bash
find $LOG_DIR -name "*.log" -print0 | while IFS= read -r -d '' arquivo; do:
    echo ''Arquivo encontrado: $arquivo''
done
```
Saia do modo de inserção do vim clicando na tecla `Esc`, e salve e feche o script com o comando `:wq`.
Execute o script com o comando:
```bash
./processamento-logs.sh
```
Ele deverá exibir o nome dos arquivos encontrados!
Em seguida, vá para a pasta dos logs:
```bash
cd
cd myapp/logs
```
Utilize o comando `grep` para filtrar as linhas de erro de um dos arquivos de log, com o comando:
```bash
grep "ERROR" myapp-backend.log
```
A saída exibirá apenas as linhas com a palavra `ERROR`.
Use o operador de redirecionamento `>` para salvar a saída desse comando em um arquivo chamado `logs-erro`:
```bash
grep "ERROR" myapp-backend.log > logs-erro
```
Verifique se o conteúdo foi salvo no arquivo, com o comando:
```bash
cat logs-erro
```
Vá para a pasta do script:
```bash
cd
cd scripts-linux
```
Abra o script com o editor de texto vim:
```bash
vim processamento-logs.sh
```
Habilite a edição do arquivo, colocando o editor no modo de inserção clicando na tecla `i`.
Apague a linha do comando `echo` dentro do laço de repetição e adicione em seu lugar o comando `grep` utilizado anteriormente.
Substitua o nome do arquivo pela variável `arquivo` e altere o arquivo `log-erro` pelo próprio nome do arquivo de log seguido por `.filtrado` para auxiliar na organização:
```bash
    grep "ERROR" “$arquivo” > "${arquivo}.filtrado"
```
Salve o script e execute-o no terminal.
Vá na pasta de logs e veja que os arquivos finalizados em `.filtrado` foram criados.
Volte para o script.
Adicione um novo `grep` que filtra linhas com a string `SENSITIVE-DATA` e utilize o operador de redirecionamento `>>`:
```bash
grep "SENSITIVE_DATA" “$arquivo” >> "${arquivo}.filtrado"
```
Salve o script e vá para a pasta de logs.
Utilize no terminal o comando `sed` para substituir informações sensíveis em um arquivo `.filtrado`:
```bash
sed 's/User password is .*/User password is REDACTED/g' myapp-backend.log.filtrado
```
Veja que a saída agora oculta a senha do usuário.
Vá para o script e adicione o comando `sed` com a opção `-i`. Essa opção fará com que o comando salve as alterações no arquivo:
```bash
sed -i 's/User password is .*/User password is REDACTED/g' "${arquivo}.filtrado"
```
Adicione também outras linhas do comando `sed` para ocultar informações como tokens, chave de API e dígitos de cartão de crédito:
```bash
        sed -i 's/User password reset request with token .*/User password reset request with token REDACTED/g' "${arquivo}.filtrado"
        sed -i 's/API key leaked: .*/API key leaked: REDACTED/g' "${arquivo}.filtrado"
        sed -i 's/User credit card last four digits: .*/User credit card last four digits: REDACTED/g' "${arquivo}.filtrado"
        sed -i 's/User session initiated with token: .*/User session initiated with token: REDACTED/g' "${arquivo}.filtrado"
```
Salve o script e execute-o.
Volte para a pasta de logs e dê um `cat` em um dos arquivos com final `.filtrado` para verificar as alterações:
```bash
cat myapp-backend.log.filtrado
```
