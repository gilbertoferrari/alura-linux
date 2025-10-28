Em seu terminal, na pasta dos arquivos de logs, rode o comando a seguir para obter a quantidade de linhas de um dos arquivos de logs com final `.unico`:
```bash
wc -l myapp-backend.log.unico
```
Na sequência, para obter a quantidade de palavras de um dos arquivos de logs com final `.unico` rode no terminal o comando abaixo :
```bash
wc -w myapp-backend.log.unico
```
Utilize o operador de redirecionamento `<` para redirecionar o conteúdo de um dos arquivos de logs com final `.unico` para o comando `wc`. Obtendo assim somente o número de linhas e em seguida o número de palavras, sem o nome do arquivo na saída:
```bash
wc -w < myapp-backend.log.unico
wc -l < myapp-backend.log.unico
```
Vá para a pasta do script, abra o script e adicione os comandos acima dentro do laço de repetição, alterando o nome do arquivo pela variável correspondente:
```bash
wc -w < "${arquivo}.unico"
wc -l < "${arquivo}.unico"
```
Crie variáveis que armazenem os valores de saída desses comandos:
```bash
num_linhas=$(wc -l < "${arquivo}.unico")
num_palavras=$(wc -w < "${arquivo}.unico")
```
Utilize o comando `echo` em conjunto com o operador de redirecionamento `>>` para armazenar esses valores em um arquivo chamado `log_stats.txt`:
```bash
echo "Arquivo: ${arquivo}.unico" >> log_stats.txt
echo "Número de linhas: $num_linhas" >> log_stats.txt 
echo "Número de palavras: $num_palavras" >> log_stats.txt 
echo "-----------------------------" >> log_stats.txt
```
Salve o script e execute-o.
Na pasta do script, verifique o conteúdo do arquivo gerado com o comando abaixo:
```bash
cat log_stats.txt
```
Abra novamente o script, e crie uma variável que salve somente o nome dos arquivos de logs processados com final `.unico`, sem o diretório, utilizando o comando `basename`:
```bash
nome_arquivo=$(basename "${arquivo}.unico")
```
Altere a linha que contém o `echo` que salva o nome do arquivo, para utilizar o valor da variável criada:
```bash
echo "Arquivo: $nome_arquivo" >> log_stats.txt
```
Salve o script.
No terminal, apague o arquivo `log-stats.txt` para termos um arquivo novo com as devidas alterações.
```bash
rm log_stats.txt
```
Rode o script e verifique novamente o conteúdo do arquivo `log_stats.txt`.
Abra novamente o script, e antes do laço de repetição, crie uma variável que armazena o caminho para um diretório chamado `logs-processados`. Também adicione o comando `mkdir` para criar esse diretório caso ele não exista:
```bash
ARQUIVO_DIR="../myapp/logs-processados"

mkdir -p $ARQUIVO_DIR
```
Utilize o comando `cat` em conjunto com o operador de redirecionamento `>>` para salvar as informações de cada arquivo de logs processados em um arquivo final na pasta criada. Para isso, adicione o trecho a seguir dentro do laço de repetição:
```bash
cat "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_DATA.log"
```
Salve o script e vá para o terminal.
No terminal, teste o comando date, conforme mostrado a seguir:
```bash
date
```
Em seguida, rode o comando `date` junto com as opções `+%F` para obter uma data formatada:
```bash
date +%F
```
Abra novamente o script, e substitua a palavra DATA no trecho do `cat` pelo comando `date` com as opções de formatação:
```bash
cat "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
```
Salve o script e vá para o terminal. Utilize o comando `sed` para substituir no script todas as ocorrências de `log_stats.txt` por um nome que utilize a data atual e também utilizando o diretório criado de logs processados:
```bash
sed -i 's/log_stats.txt/"${ARQUIVO_DIR}\/log_stats_$(date +%F).txt"/' processamento-logs.sh
```
Abra novamente o script e verifique se a substituição foi feita.
Saia do script e rode-o.
Vá para o diretório `/myapp/logs-processados` e verifique os arquivos criados.
Abra o script e adicione um bloco condicional `if` para salvar os logs no arquivo final de logs combinados com uma tag que indique se o log é do frontend ou do backend:
```bash
if [[ "$nome_arquivo" == *frontend* ]]; then
    sed 's/^/[FRONT-END] /' "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
elif [[ "$nome_arquivo" == *backend* ]]; then 
sed 's/^/[BACK-END] /' "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
else 
cat "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
fi
```
Lembre-se de excluir a linha a seguir que estará antes do bloco `if`
```bash
cat "${arquivo}.unico" >> "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
```
Fora do laço de repetição, adicione um `sort` para ordenar os logs do arquivo final `logs-combinados`:
```bash
sort -k2 "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log" -o "${ARQUIVO_DIR}/logs_combinados_$(date +%F).log"
```
Salve o script. Remova a pasta `logs-processados`. Execute o script.
Verifique o arquivo de logs combinados na pasta `logs-processados`.