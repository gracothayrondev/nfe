@AGENTS.md

## Fork truesoft: httpclient5 x JDK 8 antigo (decisão de 2026-12-09)

Contexto: os servidores do truecloud (homologação/produção, EC2) rodam **JDK 1.8.0_212**. Atenção: o `java -version` do shell no EC2 mostra 8u302, mas o serviço é iniciado com `/home/ubuntu/jdk/jdk1.8.0_212/bin/java` - confira com `ps -eo pid,args | grep '[t]ruecloud-server'`. A migração Axis2 → httpclient5 (#1184, linha 5.1.x) trouxe dois problemas que só aparecem nesse JDK (no local, 8u302, não ocorrem):

1. **httpclient5 >= 5.5** lê `jdk.net.ExtendedSocketOptions.TCP_KEEPIDLE` no static init de `DefaultHttpClientConnectionOperator` → `NoClassDefFoundError` (campo inexistente antes do 8u272). Por isso `httpclient5.version` está fixo em **5.4.4** no `pom.xml`. Não subir.
2. **~2 min de espera após a resposta da SEFAZ** (gera 504 no proxy e reenvio com cStat 539). O `close()` GRACEFUL do httpclient5 chama `SSLSocket.close()` num socket TLS em camada (`autoClose=false`); a implementação TLS do JDK 8 < 8u261 espera o `close_notify` da SEFAZ até estourar o `SO_TIMEOUT`. Correção aplicada: `DFHttpClient.close()` usa `CloseMode.IMMEDIATE`.

**Decisão:** se, com o `CloseMode.IMMEDIATE`, a espera continuar em homologação (intervalo entre o log "Resposta SEFAZ" e o retorno de `GeradorNfe.enviarLote` no truecloud), **voltar a comunicação com a SEFAZ para Axis2** (como na 5.0.69) em vez de seguir remendando o httpclient5. Atenção ao voltar: o Axis2 usa `getTimeoutRequisicaoEmMillis` como timeout de leitura e `getSoTimeoutEmMillis` como de conexão (o httpclient5 faz o inverso), então os getters do `ConfigWSNfe` no gerador-nfe (pg-backend) precisam ser invertidos de volta. A solução definitiva é atualizar o JDK dos servidores para >= 8u272; feito isso, esta seção e as restrições acima podem ser revistas.
