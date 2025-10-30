No terminal, na pasta `myapp`, rode o comando a seguir para compactar a pasta `logs-processados`:
```bash
tar -czf logs-compactados.tar.gz logs-processados/
```
Abra o script e crie um diretório temporário em uma variável, que será utilizado durante a compactação dos arquivos no script:
```bash
TEMP_DIR="../myapp/logs-temp"
mkdir -p $TEMP_DIR
```
No final do script, adicione um trecho de código que move os arquivos da pasta `logs-processados` para o diretório criado acima:
```bash
mv "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log" "$TEMP_DIR/"
mv "${ARQUIVO_DIR}/log_stats_$(date +%F).txt" "$TEMP_DIR/"
```
Logo em seguida, adicione o comando que compacta esses arquivos:
```bash
tar -czf "${ARQUIVO_DIR}/logs_$(date +%F).tar.gz" -C "$TEMP_DIR" .
```
Adicione um comando para renovar a pasta temporária:
```bash
rm -r "$TEMP_DIR"
```
Salve o script e rode-o.
Vá na pasta de logs-processados e veja que o arquivo compactado foi criado.
Nessa pasta, no terminal rode o comando a seguir para verificar o conteúdo do arquivo compactado:
```bash
tar -tzvf Nome-do-arquivo.tar.gz
```
Em seguida, rode o comando a seguir para descompactar os arquivos:
```bash
tar -xzvf Nome-do-arquivo.tar.gz
```
No script, remova a linha a seguir:
```bash
echo "Verificando os logs no diretorio $LOG_DIR"
```
Salve o script.
No terminal, abra o editor do cron, no crontab, com o comando a seguir:
```bash
crontab -e
```
Adicione no arquivo a linha a seguir, para que o script seja executado todo dia às 2 da manhã :
```bash
0 2 * * * /caminho/para/seu/script/monitoramento-logs.sh
```
Salve o arquivo.
Verifique se o cronjob foi agendado corretamente com o comando:
```bash
crontab -l
```
Para desativar a execução automática, entre novamente no crontab e exclua a linha adicionada.