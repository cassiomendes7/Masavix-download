# MASAVIX — Downloads oficiais

Repositório **público, exclusivo para distribuição de instaladores** dos aplicativos da MASAVIX — Soluções Tecnológicas.

Acesse o catálogo de apps: https://central.masavix.workers.dev/aplicativos

## Aplicativos

| Aplicativo | Plataforma | Disponibilidade |
| --- | --- | --- |
| Financeiro MASAVIX | Android (.apk) | **Em homologação**. Download público ainda não publicado. |
| Próximos apps MASAVIX | Android e/ou Windows | A disponibilizar |

## Como funcionará o download direto

Cada aplicativo terá um canal de lançamento estável, mantendo o histórico das versões anteriores:

- Financeiro: tag `financeiro-latest`, arquivo `Financeiro-Masavix.apk`
- Futuras versões: tag imutável `financeiro-vX.Y.Z`, além da atualização do canal `financeiro-latest`

**O link abaixo só funcionará após publicarmos o primeiro Release com o respectivo APK:**

```
https://github.com/cassiomendes7/Masavix-download/releases/download/financeiro-latest/Financeiro-Masavix.apk
```

O código-fonte permanece **privado** nos repositórios de desenvolvimento. Este repositório público terá apenas executáveis de distribuição, checksums e notas de versão. Nunca publicar códigos secretos, senhas, chaves de assinatura (`.jks`), `google-services.json` ou informações de clientes.

## Publicação segura

1. Homologar funcionalidades e gravação de dados antes da publicação geral.
2. Compilar APK Android assinado com chave privada fixa, guardada como segredo no repositório de desenvolvimento. Cada nova versão deve usar **a mesma chave** e um `versionCode` superior.
3. Conferir instalação e atualização em aparelho real. Instalação pode exigir permissão do Android.
4. Publicar o arquivo `.apk` no [GitHub Releases](https://github.com/cassiomendes7/Masavix-download/releases) com versão e checksum SHA-256.
5. Confirmar o download público anônimo. Só então a Central mostrará o botão de download direto.

O fluxo de publicação automatizada está preparado em `MASAVIX/Financeiro---Masavix`, no workflow `Publicar Financeiro na central de APKs`. A execução depende de segredos configurados no GitHub Actions e da aprovação da versão.

**Aviso:** a versão de teste do Financeiro possui login funcional, mas a persistência das movimentações financeiras ainda está em desenvolvimento. Não usar para guardar dados financeiros importantes até a homologação final.
