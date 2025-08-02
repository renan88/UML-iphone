# Iphone
 Modelagem e Diagramação de um Componente iPhone


#### Funcionalidades
1. **Reprodutor Musical**
   - Métodos: `tocar(String musica)`, `pausar()`, `selecionarMusica()`
2. **Aparelho Telefônico**
   - Métodos: `ligar(String numero)`, `atender()`, `desligar()`, `iniciarCorreioVoz()`
3. **Navegador na Internet**
   - Métodos: `exibirPagina(String url)`, `adicionarNovaAba()`, `atualizarPagina()`
  
### Exemplo de Diagrama UML (Mermaid)
```mermaid
classDiagram
    class ReprodutorMusical {
        +tocar(String musica)
        +pausar()
        +selecionarMusica()
    }

    class AparelhoTelefonico {
        +ligar(String numero)
        +atender()
        +desligar()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
    }

    iPhone --> ReprodutorMusical
    iPhone --> AparelhoTelefonico
    iPhone --> NavegadorInternet
```
