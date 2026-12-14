# Zé — frete de grãos

Jogo 3D no navegador: o Zé pega um frete na transportadora, carrega grãos na fazenda e entrega na embarcadora (check-in, balança e doca), cuidando da vida, do combustível e do saldo.

**Jogar:** https://huanchicayd.github.io/ze-game/

## Controles
| Tecla | Ação |
|---|---|
| W A S D | andar / dirigir |
| Mouse (clique) ou ← → | girar a câmera |
| Shift | correr / acelerar mais |
| Espaço | pular / freio de mão |
| E | entrar e sair do caminhão · ver fretes no quadro · comer na conveniência |
| F | abastecer (perto da bomba) |
| H | buzina |
| R | voltar à praça · guincho até o posto |
| M | som liga/desliga |

### Controle Xbox (ou qualquer controle no padrão do navegador)
| Botão | Ação |
|---|---|
| Analógico esquerdo | andar (intensidade variável) · virar o caminhão |
| Analógico direito | câmera |
| RT / LT | acelerar / frear e ré (pressão variável) |
| A | pular · freio de mão |
| LB | correr |
| X | entrar e sair do caminhão · ver fretes · comer |
| Y | abastecer |
| B | buzina · fechar o quadro de fretes |
| Start | guincho / voltar à praça |
| View | som liga/desliga |
| G | qualidade Leve (padrão) ou Alta |
| P | contador de FPS |

## Rodar localmente
Precisa de um servidor HTTP (abrir o arquivo direto bloqueia o carregamento do modelo):

```bash
npx serve .
```

## Créditos
- Motor 3D: [three.js](https://threejs.org) r165 (MIT), via CDN jsDelivr.
- Som do motor: “[Engine-loop heavy vehicle/tank](https://opengameart.org/content/engine-loop-heavy-vehicletank)” — Nayckron, CC-BY 3.0.
- Passos: “[Fantozzi's Footsteps](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone)” — Fantozzi, CC0.
- Personagem Zé: modelo próprio do autor do repositório.
- Cenário, sons sintetizados e código: gerados com Claude.
