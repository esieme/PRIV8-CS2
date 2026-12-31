# PRIV8 — by @dev_esieme

# PRIV8 — by @dev_esieme

Lista de todas as funções do painel. Tecla padrão do menu: `-` (pode ser trocada em **Setting**).

Todas as teclas abaixo são os valores padrão e podem ser trocadas no próprio painel (botão da tecla → pressione a nova tecla).

---

## Aba AimBot

### AimBot / TriggerBot
| Função | O que faz |
|---|---|
| **AimBot** | Mira automaticamente no inimigo dentro do FOV, enquanto a tecla de aim estiver pressionada. |
| **TriggerBot** | Atira sozinho quando há um inimigo sob a mira. |
| Ignore Teammates | O TriggerBot não atira em aliados. |
| Delay (ms) | Atraso do tiro do TriggerBot (0–200). |
| Hold Key | Tecla que ativa o TriggerBot. Sem tecla ("Always on") ele fica sempre ligado. ESC ao escolher a tecla deixa sempre ligado. |
| **No Recoil** | Puxa a mira contra o recuo da arma enquanto você dá spray. Não remove o spread. |
| Strength (%) | Força do No Recoil (0–100). |

### AimBot Setting
| Função | O que faz |
|---|---|
| Aim FOV | Tamanho do círculo de mira (30–150). |
| Smooth | Suavidade do movimento da mira (1–30). |
| MaxDistance | Distância máxima dos alvos (15–150). |
| TargetBone | Osso alvo: cabeça, pescoço, tronco ou quadril. |

### FOV Setting
| Função | O que faz |
|---|---|
| Draw FOV | Desenha o círculo do FOV na tela. |
| Rainbow FOV | Círculo com cor arco-íris. |
| Color | Cor do círculo. |
| Aim FOV | Tamanho do círculo (30–300). |

### KeyBind
| Função | O que faz |
|---|---|
| KeyMode | Como as teclas de aim combinam (None / And / Or). |
| 1st Key / 2nd Key | Teclas do AimBot. Padrão: `Shift` e `Ctrl`. |

---

## Aba Visual

### Visual
| Função | O que faz |
|---|---|
| **ESP** | Liga o ESP. |
| **2D Radar** | Radar 2D no canto da tela. |
| **Team ESP** | Mostra também os aliados. |

### ESP Options
Box, BoxFilled, Line (linha até o jogador), Skeleton, HealthBar, Name, Distance, Weapon.

| Função | O que faz |
|---|---|
| **Armor Bar** | Barra azul de colete do lado direito da box. (novo, vindo do ColdestCS2) |
| **Ammo** | Mostra a munição do pente ao lado do nome da arma. (novo) |
| **Head Dot** | Ponto vermelho na cabeça do inimigo. (novo) |
| **Flags** | Texto ao lado da box: dinheiro, kevlar/capacete (K/HK), defuser, SCOPED, RELOADING, FLASHED, DEFUSING. (novo) |
| **Offscreen Arrow** | Seta na borda da mira apontando para inimigos fora da tela, com distância. Slider Arrow Radius. (novo) |

### World ESP (dentro de ESP Options)
| Função | O que faz |
|---|---|
| **Dropped Weapons** | Nome das armas jogadas no chão e C4 solta. |
| **Grenades** | HE/flash/smoke/molotov/decoy no ar, com arco do tempo do pavio. |
| **Smoke Radius** | Círculo do raio da smoke com contagem regressiva (aproximada). |
| **Molotov Radius** | Círculos do fogo com contagem regressiva (aproximada). |
| **Grenade Warning** | Aviso no topo da tela quando uma granada inimiga está perto. |
| **Hostages** | Marca os reféns. |
| World Distance | Distância máxima desses itens (10–200 m). |

O radar é circular; posição e tamanho ajustáveis nos sliders RadarX/RadarY/RadarSize. O ESP continua funcionando com você morto e o Team ESP mostra aliados.

### ESP Setting
| Função | O que faz |
|---|---|
| Radar scale | Escala do radar (1–20). |
| Distance | Distância máxima do ESP (10–100). |
| BoxType | Box normal ou box de cantos. |

### ESP Colors
Cores de Enemy, AimTarget, Team e Shadow; alpha Global e Shadow.

---

## Aba Misc

### C4
| Função | O que faz |
|---|---|
| **C4 Timer** | Mostra o tempo da bomba plantada e se dá para defusar a tempo. |
| **C4 Location** | Marca a localização da bomba na tela. |
| **C4 Carrier** | Mostra qual TR está carregando a bomba: card "BOMB CARRIER" com o nome no canto superior esquerdo e tag vermelha "C4" sobre a cabeça dele. (novo, não testado em partida) |

### Player
| Função | O que faz |
|---|---|
| **NoFlash** | Remove o efeito da flash. |
| **Bunny Hop** | Segure a tecla de pulo para ficar pulando. Tecla padrão: `Alt` (deve ser a mesma que você usa para pular no CS2). |
| Speed Boost | Aumenta a velocidade durante o bhop. Max Speed 300–900. |
| **Noclip (7s)** | Atravessa paredes por 7 segundos. Tecla padrão: `N`. |
| **Air Strafe** | No ar, pressiona A/D para você seguindo o movimento do mouse. |
| **Rapid Fire** | Segure a tecla para clicar o mais rápido que a arma permite. Tecla padrão: `X`. Rate 25–200 ms. |
| **Slow Walk** | Segurando `Shift`, limita sua velocidade (10–130). Só funciona em servidor local / com sv_cheats, como o Speed Boost. (novo) |
| **Anti AFK** | Mexe o mouse 1 pixel a cada 25 s parado, com o CS2 em foco. (novo) |
| **Hit Marker / Hit Damage / Hit Sound** | X na mira, número de dano flutuante e bip quando você acerta. Detecção pelo dano acumulado da partida. Duração 200–2000 ms. (novo, não testado) |

### View
| Função | O que faz |
|---|---|
| **Spectator List** | Mostra quem está te observando. |
| **Spectate Enemies** | Quando morto, setas Direita/Esquerda alternam entre todos os jogadores vivos, inclusive inimigos. |
| **FOV Changer** | Muda o campo de visão (60–140). |
| **Third Person** | Alterna entre primeira e terceira pessoa. Tecla padrão: `V`. |

---

## Aba World

Tudo desenhado só na sua tela. Ninguém mais vê.

| Função | O que faz |
|---|---|
| **Time of day** | Default / Day / Night. Mexe na iluminação do mapa (céu, exposição). |
| **Night Darkness** | Escuridão da noite desenhada por cima da tela (0–95%). Padrão 80%. |
| **Weather** | None / Rain / Snow. Chuva ou neve desenhadas no overlay. |
| **Stars (night)** | Estrelas piscando no céu quando está em Night. (novo) |
| **Lightning** | Raios com flash na tela a cada X segundos (2–30). (novo) |
| **Vignette** | Escurece as bordas da tela (0–100%). (novo) |

---

## Aba Setting

### System
| Função | O que faz |
|---|---|
| Crosshair | Liga a mira customizada. |
| **Recoil Crosshair** | Anel que mostra para onde as balas vão durante o spray. Posição aproximada. (novo) |
| **Watermark** | Etiqueta PRIV8 + FPS no canto superior direito. (novo) |
| **Keybind List** | Card à esquerda (abaixo do radar) com as funções ligadas e suas teclas. (novo) |
| **Sniper Crosshair** | Mira pequena ao segurar AWP/Scout/auto-sniper sem scope. (novo) |
| MaxFramerate | Limite de FPS do overlay (30–500). |

### Crosshair
Tamanho, cor e tipo (cruz ou círculo).

### Menu
Tecla do menu. Padrão: `-`.

### Config
Generate ConfigFile, Save, Load e Delete das configurações em arquivo `.json`. As configurações só são salvas quando você clica em **Save**.

### Exit
Fecha o programa.

---

## Extras sempre ativos
- Contador de FPS no canto superior esquerdo.
- O painel só reage quando o CS2 é a janela em foco.

## Não funciona / removido
- **Do ColdestCS2 não portado** (precisam rodar dentro do jogo): skins/inventário, chams/glow, ambiente, viewmodel/aspect, tracers, auto buy/accept, rage/anti-aim. Edge Jump também não dá de fora.
- **Skin Changer**: removido. Não conseguimos fazer as skins aparecerem visualmente de fora do jogo.
- **Chuva/neve reais do mapa**: o mapa não tem esse efeito para ligar, por isso a chuva e a neve são desenhadas por cima da tela.

## Ainda sem teste completo em partida real
Bhop com Alt, Speed Boost, TriggerBot em luta real, FOV, C4 Timer/Location, Noclip, Air Strafe, Rapid Fire, No Recoil e o modo Day/Night.


**PARA OBTER UMA KEY ENTRE EM CONTATO NO INSTAGRAM OU DISCORD - DC: samuxxc_**

<img width="1024" height="768" alt="cs2_oj5TKcCjCi" src="https://github.com/user-attachments/assets/ff1948df-efb5-406e-a19d-f29b161b258f" />

<img width="1024" height="768" alt="cs2_dxM4EH2HXE" src="https://github.com/user-attachments/assets/0d013553-4996-4355-a2d7-125a83e9b56d" />

<img width="1024" height="768" alt="cs2_VrH35nwfik" src="https://github.com/user-attachments/assets/c61b8d90-02e8-46c0-ba88-d4751831c0fb" />

<img width="1024" height="768" alt="MrtZgEdY0l" src="https://github.com/user-attachments/assets/6289dff3-2138-42d8-946f-cb47d15e2811" />

<img width="1024" height="768" alt="cs2_4OTlZBMos1" src="https://github.com/user-attachments/assets/1c31094c-473e-4813-a3f4-91d2723bca49" />
