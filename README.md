# FirstPerson_Test

> Demonstração de **primeira pessoa em 3D** na **Godot Engine**, com estética retrô (shaders PSX/VHS), lanterna, iluminação com *Lightmap GI* e suporte a teclado + controle.

**Versão do Godot:** Godot 4.8

![Sala 3D em primeira pessoa com estética PSX](docs/media/gameplay.png)

## Sobre o projeto

Este projeto demonstra a criação de um controlador em primeira pessoa em um ambiente 3D fechado com objetos interativos e pós-processamento estilizado:

- **Personagem em primeira pessoa:** movimentação com teclado ou gamepad, câmera fluida, pulo e lanterna ([`Player/Player.tscn`](Player/Player.tscn) · [`Player.gd`](Player/Player.gd)).
- **Iluminação pré-calculada (*Lightmap GI*):** sala mobiliada com objetos 3D e luzes pré-renderizadas em [`Scenes/Scene.tscn`](Scenes/Scene.tscn).
- **Shaders retrô ([`Shaders/`](Shaders/)):** pós-processamento PS1/PSX ([`PSX.gdshader`](Shaders/PSX.gdshader), [`PSX-Camera.gdshader`](Shaders/PSX-Camera.gdshader)), efeito VHS/CRT ([`VHS.gdshader`](Shaders/VHS.gdshader)), destaque de itens ([`ItemHighlight.gdshader`](Shaders/ItemHighlight.gdshader)), ruído de tela ([`ScreenNoise.gdshader`](Shaders/ScreenNoise.gdshader)) e céu ([`SkyShader.gdshader`](Shaders/SkyShader.gdshader)).
- **Interfaces:** menu principal ([`UI/MainMenu.tscn`](UI/MainMenu.tscn)) e menu de pausa ([`UI/Pause.tscn`](UI/Pause.tscn)).

## Controles

| Tecla / Controle | Ação |
|---|---|
| `W` `A` `S` `D` / Analógico esquerdo | Mover |
| Mouse / Analógico direito | Olhar |
| `Espaço` | Pular |
| `F` | Ligar / desligar lanterna |
| `Esc` | Pausar / Menu |

## Estrutura principal

- [`Scenes/Scene.tscn`](Scenes/Scene.tscn) · [`Scene.gd`](Scenes/Scene.gd) — cena principal da sala 3D com *Lightmap GI*
- [`Player/`](Player/) — cena e script do jogador em primeira pessoa
- [`Shaders/`](Shaders/) — shaders de pós-processamento PSX, VHS, destaque de item e céu
- [`Objects/`](Objects/) e [`MapBuilder/`](MapBuilder/) — ventilador de teto e biblioteca de props
- [`UI/`](UI/) — menu inicial e tela de pausa
- [`assets/`](assets/) — modelos `.glb` e texturas

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/FirstPerson_Test.git
   ```
2. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
3. Pressione `F5` para iniciar na cena principal ([`Scenes/Scene.tscn`](Scenes/Scene.tscn)).

## Créditos (Modelos e Shaders)

### Shaders
- [PS1/PSX Postprocessing](https://godotshaders.com/shader/ps1-psx-postprocessing/)
- [PSX Style Camera Shader](https://godotshaders.com/shader/psx-style-camera-shader/)
- [Collectable Item Shining Highlight](https://godotshaders.com/shader/collectable-item-shining-highlight/)
- [VHS and CRT Monitor Effect](https://godotshaders.com/shader/vhs-and-crt-monitor-effect/)
- [Analog Monitor](https://godotshaders.com/shader/analog-monitor/)

### Modelos
- [Furniture Kit (Poly Pizza)](https://poly.pizza/bundle/Furniture-Kit-NoG1sEUD1z)
- [Modelo adicional (Poly Pizza)](https://poly.pizza/m/DgOCW9ZCRJ)
