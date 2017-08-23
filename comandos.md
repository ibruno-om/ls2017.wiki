## Wiki de Comandos Linux

**a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.**

> cat --number <nome_arquivo>

**b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.**

> find . -type f | wc -l *.java | sort -nr

**c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.**

> ls *Teste.java | wc -l

**d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.**

> grep -ls main *.java

**(i) Qual a função do comando history;**
> Lista os últimos comandos digitados no terminal 

**(ii) Qual o utilitário empregado para exibir a documentação de determinado comando?**
> O comando **man <comando>**

**(iii) Qual a função do utilitário ou comando rsync?**
> O rsync é um utilitário utilizado para transferência de arquivos, locais ou remotos.

**(iv) Qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?**
> Um comando que pode ser utilizado para monitorar mudanças em um arquivo de log é o **tail -F <nome_arquivo>**.