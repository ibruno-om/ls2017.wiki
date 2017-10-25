## VisualVM

Conforme a própria descrição do site, o VisualVM é um software open source para monitoramento de aplicações em Java em tempo de execução. Podendo disponibilizar a analise de aplicações locais e remotas, informar as configurações do processo e suas variáveis de ambiente, monitorar a performance e uso de memória, visualizar as threads, entre outras informações pertinentes aos desenvolvedores de aplicações Java no quesito de uso de recursos e mapa de atividades.

## Resultados Obtidos com a execução do Eclipse

PID: 11496
Host: localhost
Main class: org.eclipse.equinox.launcher.Main
Arguments: -os win32 -ws win32 -arch x86_64 -showsplash C:\Arquivos\eclipse\\plugins\org.eclipse.epp.package.common_4.7.0.20170620-1800\splash.bmp -launcher C:\Arquivos\eclipse\eclipse.exe -name Eclipse --launcher.library C:\Arquivos\eclipse\\plugins/org.eclipse.equinox.launcher.win32.win32.x86_64_1.1.500.v20170531-1133\eclipse_1624.dll -startup C:\Arquivos\eclipse\\plugins/org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar --launcher.appendVmargs -exitdata 26dc_8c -product org.eclipse.epp.package.jee.product -vm C:\ProgramData\Oracle\Java\javapath\javaw.exe -vmargs -Dosgi.requiredJavaVersion=1.8 -Dosgi.instance.area.default=@user.home/eclipse-workspace -XX:+UseG1GC -XX:+UseStringDeduplication -Dosgi.requiredJavaVersion=1.8 -Xms256m -Xmx1024m -jar C:\Arquivos\eclipse\\plugins/org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar

JVM: Java HotSpot(TM) 64-Bit Server VM (25.131-b11, mixed mode)
Java: version 1.8.0_131, vendor Oracle Corporation
Java Home: C:\Program Files\Java\jre1.8.0_131
JVM Flags: <none>

Heap dump on OOME: disabled

![Image 1](https://github.com/ibruno-om/ls2017/blob/master/visualvm/visualvm1.png)

![Imagem 2](https://github.com/ibruno-om/ls2017/blob/master/visualvm/visualvm2.png)