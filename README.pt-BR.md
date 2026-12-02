# Contador totalmente customizável para OBS

[English](README.md)

Contador regressivo ou progressivo em um único arquivo HTML para o OBS Studio. Mantém o tempo correto ao trocar de cena ou recarregar a fonte e não precisa de servidor nem dependências.

## Recursos

- Contagem regressiva ou progressiva
- Horas, minutos e segundos (7 horas por padrão)
- Fonte, Google Fonts, cores, contorno, sombra e fundo
- Cor de alerta, cor/texto no fim, piscar e bipe opcional
- Barra ou anel de progresso
- Rótulo acima ou abaixo do tempo
- Estado salvo no `localStorage`
- Atalhos pelo recurso **Interagir** do OBS

## Tutorial rápido

1. Baixe o arquivo `timer.html`.
2. Abra no navegador e use o painel de configuração à direita.
3. Ajuste o tempo e o visual.
4. Clique em **Copiar** na seção “URL para o OBS”.
5. No OBS, adicione uma **Fonte de navegador** e selecione o arquivo local ou cole a URL `file:///...` gerada.
6. Use uma área como `1000 × 300` e redimensione conforme sua cena.

Contador de 7 horas que inicia sozinho:

```text
file:///C:/caminho/para/timer.html?h=7&autostart=1&panel=0
```

Sete horas com barra e alerta amarelo nos últimos 10 minutos:

```text
file:///C:/caminho/para/timer.html?h=7&autostart=1&bar=bar&barWidth=900&warnAt=600&size=200&panel=0
```

## Controles durante a live

Clique com o botão direito na fonte e escolha **Interagir**:

| Tecla | Ação |
|---|---|
| Espaço | Iniciar / pausar |
| R | Zerar |
| Cima / Baixo | Somar / subtrair 1 minuto |
| Esquerda / Direita | Somar / subtrair 10 segundos |
| H | Mostrar / esconder o painel |

O contador usa relógio absoluto: recarregar a fonte ou trocar de cena não perde o tempo já decorrido.

## Licença

MIT. Consulte [LICENSE](LICENSE).
