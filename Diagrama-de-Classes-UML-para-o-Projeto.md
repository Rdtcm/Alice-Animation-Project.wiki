```mermaid

classDiagram
    class Personagem {
        -String nome
        -double posicaoX
        -double posicaoY
        -double posicaoZ
        +mover() void
        +falar(mensagem String) void
        +interagir() void
    }

    class Humano {
        -int idade
        -String[] habilidades
        +planejar() void
        +mobilizarComunidade() void
    }

    class Robo {
        -int nivelBateria
        -String[] dadosColetados
        +coletarDados() void
        +analisar() void
        +emitirLuz(cor String) void
    }

    class Ambiente {
        -ObjetoInterativo[] objetos
        +adicionarObjeto() void
        +removerObjeto() void
        +atualizar() void
    }

    class Rio {
        -int nivelPoluicao
        -boolean aguaLimpa
        +getNivelPoluicao() int
        +setNivelPoluicao(nivel int) void
        +atualizarEstado() void
    }

    class ObjetoInterativo {
        -String nome
        -Vector3 posicao
        +interagir() void
    }

    class Planta {
        -int idade
        -boolean crescida
        +crescer() void
    }

    class Animal {
        -String especie
        -boolean saudavel
        +mover() void
        +alimentar() void
    }

    class Peixe {
        -String tipo
        -boolean nadando
        +nadar() void
        +emergir() void
    }

    Personagem <|-- Humano
    Personagem <|-- Robo
    Ambiente <|-- Rio
    ObjetoInterativo <|-- Planta
    ObjetoInterativo <|-- Animal
    Animal <|-- Peixe
    Ambiente o-- ObjetoInterativo

    note for Personagem "ABSTRAÇÃO: A classe Personagem define\no comportamento geral para todos os personagens"
    note for Rio "ENCAPSULAMENTO: nivelPoluicao é privado e\nacessado apenas por getters/setters"
    note for Humano "HERANÇA: Humano herda de Personagem\ne adiciona propriedades específicas"
    note for Robo "POLIMORFISMO: Robo implementa métodos\nde Personagem de forma específica para robôs"
    note for Animal "HIERARQUIA: Animal é superclasse de Peixe\nmostrando relação de herança"
    note for Ambiente "PERSISTÊNCIA DE ESTADO: O ambiente mantém o estado\ndos objetos interativos"
    note for Peixe "TYPING: Peixe tem tipo específico\n(tipo: String) definido"
```