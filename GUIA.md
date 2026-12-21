# Primeiros passos

[Sobre o APEX](README.md) · [Downloads](https://github.com/sanchesmp/apex/releases/latest)

## 1. Celular Android

1. Em Releases, baixe **APEX.apk** no celular Android ARM64. Ignore os arquivos Source code que o GitHub gera para a documentação.
2. Abra o APK e siga as instruções de instalação do Android. Se precisar autorizar a instalação dessa origem, retire a permissão depois.
3. Abra o APEX, configure seu perfil e escolha os objetivos. A edição pública tem instalação independente da edição pessoal.
4. Para atualizar, instale o novo arquivo da mesma edição por cima da versão anterior.

## 2. Relógio Wear OS

O arquivo **APEX-Watch.apk** é instalado no relógio. Abrir esse arquivo no celular não instala o app no pulso.

Com o relógio e o computador na mesma rede de confiança, baixe o APK do relógio e use o ADB das [Platform Tools](https://developer.android.com/tools/releases/platform-tools).

1. No relógio, ative as opções do desenvolvedor e a depuração sem fio. Abra a opção para parear com código.
2. Na pasta do APK, substitua os endereços e portas abaixo pelos que aparecem no relógio. O pareamento e a conexão costumam usar portas diferentes.
3. Digite o código quando o ADB solicitar.

~~~text
adb pair IP_DO_RELOGIO:PORTA_DE_PAREAMENTO
adb connect IP_DO_RELOGIO:PORTA_DE_CONEXAO
adb -s IP_DO_RELOGIO:PORTA_DE_CONEXAO install -r APEX-Watch.apk
adb disconnect IP_DO_RELOGIO:PORTA_DE_CONEXAO
~~~

Desative a depuração sem fio depois da instalação. Para sincronizar, use o celular pareado ao relógio e as duas edições públicas.

## 3. Primeira série

No celular, abra a ficha e toque em **Enviar treino ao relógio**. No Pulso, use **Receber ficha**, selecione o exercício e toque em **Iniciar série**. Revise os números com **+1** ou **−1**. Use **Enviar séries** para transferir as pendências.

Em **Fim automático**, escolha **Adaptativo • 6 a 12 s** para ajustar a espera pelo ritmo da série. Após três intervalos, o detector considera o dobro do intervalo mediano recente. O tempo de descanso entre séries é configurado separadamente em **Ajustar descanso**.

## 4. Comparar câmera e pulso

1. No Pulso, ative **Transmitir série e bpm ao vivo**.
2. No celular, abra **Comparar contagem com a câmera**. Apoie o celular e enquadre as articulações usadas no exercício.
3. Selecione o mesmo exercício nos dois dispositivos. Toque em **Câmera + Pulso** antes de iniciar a série no relógio.
4. Ao terminar, envie a série e confira as contagens antes de salvar. Se aparecer uma leitura parcial, confira o motivo e ajuste manualmente.

## 5. Fotos, espelho e Coach

Use luz frontal e mantenha distância semelhante entre fotos. Para acompanhar o corpo, inclua pés e cabeça na imagem. Use **Procurar rosto e corpo na foto** e confira se os pontos acompanham as áreas visíveis.

Em **Barba AR**, experimente um estilo com o rosto centralizado. Se o contorno sair de posição, interrompa e confira no espelho antes de cortar.

Para usar o Coach, selecione o modelo e siga as instruções de configuração. O modo local pode exigir um download inicial. Se usar uma API, cadastre sua própria chave no aparelho e confira o destino antes de enviar fotos.

## Problemas comuns

- **Sem sinal** — confira o pareamento, a transmissão e se os dois APKs pertencem à mesma edição.
- **Contagem irregular** — confira o enquadramento e ajuste a posição do relógio. Use a correção manual.
- **Falha ao atualizar** — confira a edição e a assinatura antes de desinstalar. A desinstalação pode apagar registros locais.
