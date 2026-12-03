# JKHA — Tradução PT-BR (estrutura de trabalho)

Este repositório será usado para organizar a validação da tradução de *Just Kiss Him Already!*.

## Estado real do projeto

- O projeto-fonte reconstruído e o pacote de tradução existem em arquivos ZIP separados, fora deste repositório.
- A tradução ainda **não foi validada** pelo Ren'Py 8.2.1, nem testada no jogo ou no Android.
- **Ainda não existe APK traduzido.**
- O workflow incluído abaixo faz somente validação estática com `lint`; ele **não compila APK**.
- A instalação original e os saves devem permanecer intactos.

## Por que o projeto completo não está neste repositório

Este repositório está público. Não envie para cá o APK original, assets, scripts proprietários ou o projeto reconstruído completo sem autorização para armazená-los/redistribuí-los. O kit contém apenas documentação e automação genérica.

## Próximo passo

Depois de confirmar que você tem autorização para armazenar os arquivos do jogo em um serviço remoto, coloque a pasta do projeto Ren'Py na raiz deste repositório (a raiz deve conter `game/`). O workflow reconhecerá o projeto e executará `lint` com Ren'Py 8.2.1. Se a pasta `game/` ainda não existir, o workflow termina sem erro e informa que a validação foi ignorada.

## Preservação da instalação original

Não instale um APK experimental por cima do jogo original. Uma compilação paralela exige identificador de pacote Android diferente e assinatura própria; saves e assinatura não são herdados automaticamente.
