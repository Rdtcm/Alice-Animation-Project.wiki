```mermaid

classDiagram
    class Personagem {
        -String nome
        -double posicaoX
        -double posicaoY
        -double posicaoZ
    }

    class Humano {
        -int idade
        -String[] habilidades

    }

    class Robo {
        -int nivelBateria
        -String[] dadosColetados
   
    }

    class Ambiente {
        -ObjetoInterativo[] objetos

    }

    class Rio {
        -int nivelPoluicao
        -boolean aguaLimpa
 
    }

    class ObjetoInterativo {
        -String nome
        -Vector3 posicao
   
    }

    class Planta {
        -int idade
        -boolean crescida
    
    }

    class Animal {
        -String especie
        -boolean saudavel
      
    }

    class Peixe {
        -String tipo
        -boolean nadando
        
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