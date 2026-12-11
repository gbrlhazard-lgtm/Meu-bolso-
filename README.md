# Meu Bolso

Projeto Android inicial de controle financeiro pessoal, com interface local em HTML dentro de um WebView.

## Recursos
- Registro de entradas e despesas
- Categorias de movimentação
- Saldo, entradas e despesas do mês
- Limite mensal com indicador visual
- Histórico com exclusão de lançamentos
- Exportação de backup JSON
- Dados armazenados localmente no aparelho (localStorage)

## Gerar o APK
Este ambiente preparou o código-fonte, mas não possui Android SDK/Gradle para compilar e assinar um APK aqui.

1. Instale o Android Studio em um computador.
2. Abra a pasta `MeuBolso` no Android Studio.
3. Aguarde a sincronização do Gradle e a instalação dos componentes solicitados.
4. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfira o APK para o Android e instale. Talvez seja necessário autorizar a instalação pelo app usado para abrir o arquivo.

O app não solicita internet, login ou acesso a dados bancários. Os registros ficam no armazenamento do WebView deste aparelho. Desinstalar ou limpar os dados do app pode apagar os lançamentos; use Exportar para guardar um backup.
