Vá para a pasta com os arquivos de logs:
```bash
cd myapp/logs
```
Utilize o comando `sort` no terminal para ordenar os logs de um arquivo `.filtrado` de acordo com a data:
```bash
sort myapp-backend.log.filtrado
```
Teste a opção `-r` para ordenar o arquivo de forma decrescente:
```bash
sort -r myapp-backend.log.filtrado
```
Como o `sort` não salva a ordenação diretamente no arquivo, podemos usar a opção `-o` para salvar sua saída em um arquivo chamado `logs-ordenados`:
```bash
sort myapp-backend.log.filtrado -o logs-ordenados
```
Vá para o script de monitoramento de logs e adicione o comando `sort`. Lembre-se de alterar o comando no script com as variáveis adequadas:
```bash
sort "${arquivo}.filtrado" -o "${arquivo}.filtrado"
```
Salve o script e execute-o.
Abra a pasta de logs e veja que agora os arquivos de logs estão ordenados:
```bash
cat myapp-backend.log.filtrado
```
Na pasta de logs, use o comando `uniq` para remover as linhas duplicadas de um arquivo `.filtrado`:
```bash
uniq myapp-backend.log.filtrado
```
A saída desse comando mostra os logs filtrados sem duplicatas.
Para salvar a saída desse comando em um arquivo chamado `logs-sem-duplicatas`, utilize um operador de redirecionamento, como o `>`:
```bash
uniq myapp-backend.log.filtrado > logs-sem-duplicatas
```
Abra o script e adicione o comando `uniq` dentro do laço de repetição. Substitua os nomes dos arquivos pelas devidas variáveis, criando um arquivo com o final `.unico` que salvará a saída do comando:
```bash
uniq "${arquivo}.filtrado" > "${arquivo}.unico"
```
Salve o script e execute-o.
Na pasta de logs, verifique a criação dos arquivos `.unico` e seu conteúdo:
```bash
cat myapp-backend.log.unico
```
Ainda na pasta de logs, utilize o comando `diff` para analisar as diferenças entre dois arquivos:
```bash
diff myapp-backend.log myapp-backend.log.unico
```
Lembre-se que a sintaxe da saída desse comando mostra algumas informações.
As letras indicam quais operações foram aplicadas, podendo ser:

- **d:** Linha deletada no arquivo original;
- **c:** Linha alterada (com mudanças);
- **a:** Linha adicionada no arquivo modificado. Os números indicam as linhas nos arquivos.

Experimente também utilizar o `diff` para comparar um arquivo com ele mesmo. Assim, a saída será nula, indicando que não há nenhuma diferença entre os arquivos:
```bash
diff myapp-backend.log myapp-backend.log
```
