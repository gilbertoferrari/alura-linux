Crie uma pasta chamada `scripts-linux` com o comando:
```bash
mkdir scripts-linux
```
Entre na pasta com o comando:
```bash
cd scripts-linux
```
Utilize o editor de texto `vim` para criar um script bash chamado monitoramento-logs.sh
```bash
vim monitoramento-logs.sh
```
Habilite o modo de inserção no vim, clicando na tecla `i`.
No script, crie uma variável que armazena o caminho para o diretório em que os arquivos de logs estão armazenados. Em seguida faça o script exibir uma mensagem na tela, conforme mostrado a seguir:
```bash
#!/bin/bash

LOG_DIR="../myapp/logs"
echo "Verificando os logs no diretorio $LOG_DIR" 
```
Saia do modo de inserção e vá para o modo de comando do vim, clicando na tecla `Esc`.
Salve o script e saia do editor digitando o comando a seguir:
```bash
:wq
```
Dê a permissão de execução para o script, rodando o comando:
```bash
chmod 755 monitoramento-logs.sh
```
Em seguida, execute o script com o comando:
```bash
./monitoramento-logs.sh
```
