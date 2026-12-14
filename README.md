# Nitro Rush

Jogo de corrida arcade 3D que roda direto no navegador, inspirado em Asphalt 8.

**Jogar:** https://adegadoedu.github.io/NitroRush/

**App Android:** [baixar nitrorush.apk](https://github.com/adegadoedu/nitrorush/releases/latest/download/nitrorush.apk)

## O que tem

- Modo carreira com 12 eventos, dinheiro, garagem com 5 carros e 4 tipos de melhoria
- Corrida rápida em 4 pistas: Costa do Sol, Cânion Vermelho, Neon Noturno e Serra dos Pinheiros
- Túneis, pontes, viaduto em 8, morros e curvas inclinadas
- Nitro, drift, saltos com barrel roll e takedowns
- Colisões entre carros, batidas e assistência de curva
- 3 câmeras, som sintetizado e controles de toque no celular

## Controles

| Tecla | Ação |
|---|---|
| ← → | Virar |
| ↓ | Frear |
| Shift + seta | Drift |
| Espaço | Nitro |
| C | Trocar câmera |
| P / Esc | Pausa (Q sai da corrida) |
| M | Som |

O carro acelera sozinho. O progresso da carreira fica salvo no navegador de cada jogador.

## Créditos

- Modelo 3D do carro: "Car Concept" de Eric Chadwick / Darmstadt Graphics Group, licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modificado: otimizado, recolorido e sem logotipos.
- Rochas, penhascos, árvores e samambaias: [Poly Haven](https://polyhaven.com) (CC0), via repositório de assets do Babylon.js.
- Iluminação HDRI: Poly Haven via pmndrs/assets (CC0).
- Motor 3D: [three.js](https://threejs.org) (MIT), carregado do jsDelivr.


## App Android (APK)

O APK é gerado sozinho pelo GitHub Actions (`.github/workflows/gerar-apk.yml`) sempre que o `index.html` ou os `assets` mudam, e fica em **Releases**. O three.js e o PeerJS vão dentro do app. Para o celular aceitar atualizações por cima da versão instalada, os segredos `ANDROID_KEYSTORE` e `ANDROID_KEY_PASS` precisam estar cadastrados em Settings > Secrets and variables > Actions.
