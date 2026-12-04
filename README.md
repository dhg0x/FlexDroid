# FlexDroid

Módulo Xposed (LSPosed) para Android com root que permite criar **patches** para
qualquer app sem programar: você escolhe um método do app e altera o valor de
retorno ou os argumentos dele em tempo de execução.

## Como funciona

1. **Novo patch** – escolha o app alvo e dê um nome ao patch.
2. **Adicionar units** – na primeira vez o FlexDroid processa o APK inteiro do
   app (todas as classes e métodos) e salva o resultado em
   `files/extracted/<pacote>`; depois disso a lista abre na hora, até o app ser
   atualizado. Busque a classe, toque nela, marque os métodos e toque em
   “Adicionar”. Cada método vira uma *unit*.
3. **Editar a unit** – para o retorno e para cada argumento, escolha entre não
   alterar, definir um valor ou `null`. Em métodos `void` dá para anular o método
   (ele não executa).
4. **Ativar** – ligue o interruptor do patch e reinicie o app alvo.

Tipos que aceitam valor: `boolean`, `byte`, `short`, `char`, `int`, `long`,
`float`, `double`, as classes equivalentes (`Integer`, `Boolean`…), `String` e
`CharSequence`. Os demais objetos só aceitam `null`.
