# Estado técnico e limitações

## Base de trabalho existente

O pacote `JKHA_PTBR_projeto_fonte_reconstruido.zip` foi montado a partir dos assets extraídos do APK Android 0.9.4 e de oito scripts `.rpy` fornecidos separadamente. O pacote `JKHA_PTBR_entrega.zip` contém os arquivos da tradução e instruções de integração.

## O que ainda não foi confirmado

1. Os IDs da tradução precisam ser comparados com um esqueleto gerado pelo próprio Ren'Py.
2. É necessário executar `lint` com Ren'Py 8.2.1.
3. É necessário abrir e testar o jogo em ambiente desktop para conferir diálogos, menus, variáveis, fontes e telas.
4. A configuração Android (SDK, ferramentas, pacote, keystore e assinatura) ainda não foi preparada/testada.
5. Não foi gerado APK traduzido.

## Observação importante sobre o Android

O workflow fornecido neste kit é somente para `lint` do projeto Ren'Py. Ele não instala/configura o SDK Android e não cria APK. Uma automação de APK só deve ser adicionada depois que o projeto passar no lint e houver um processo de build Android reproduzível e validado.

## Referência de integração

Consulte `INTEGRACAO_E_APK.md` dentro do pacote `JKHA_PTBR_entrega.zip` e `LEIA-ME_PRIMEIRO.md` dentro do pacote reconstruído. Esses documentos marcam explicitamente as etapas não testadas.
