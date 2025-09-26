```mermaid

@startuml

class Personagem {
  - nome: String
  - posicaoX: double
  - posicaoY: double
  - posicaoZ: double
  + mover(): void
  + falar(mensagem: String): void
  + interagir(): void
}

class Humano {
  - idade: int
  - habilidades: String[]
  + planejar(): void
  + mobilizarComunidade(): void
}

class Robo {
  - nivelBateria: int
  - dadosColetados: String[]
  + coletarDados(): void
  + analisar(): void
  + emitirLuz(cor: String): void
}

class Ambiente {
  - objetos: ObjetoInterativo[]
  + adicionarObjeto(): void
  + removerObjeto(): void
  + atualizar(): void
}

class Rio {
  - nivelPoluicao: int
  - aguaLimpa: boolean
  + getNivelPoluicao(): int
  + setNivelPoluicao(nivel: int): void
  + atualizarEstado(): void
}

class ObjetoInterativo {
  - nome: String
  - posicao: Vector3
  + interagir(): void
}

class Planta {
  - idade: int
  - crescida: boolean
  + crescer(): void
}

class Animal {
  - especie: String
  - saudavel: boolean
  + mover(): void
  + alimentar(): void
}

class Peixe {
  - tipo: String
  - nadando: boolean
  + nadar(): void
  + emergir(): void
}

Personagem <|-- Humano
Personagem <|-- Robo
Ambiente o-- ObjetoInterativo
Rio --|> Ambiente
Planta --|> ObjetoInterativo
Animal --|> ObjetoInterativo
Animal <|-- Peixe

note top of Personagem: ABSTRAÇÃO\nA classe Personagem define\no comportamento geral para\ntodos os personagens

note right of Rio: ENCAPSULAMENTO\nnivelPoluicao é privado e\nacessado apenas por getters/setters

note left of Humano: HERANÇA\nHumano herda de Personagem\ne adiciona propriedades\nespecíficas

note right of Robo: POLIMORFISMO\nRobo implementa métodos\nde Personagem de forma\nespecífica para robôs

note left of Animal: HIERARQUIA\nAnimal é superclasse de Peixe\nmostrando relação de herança

note bottom of Ambiente: PERSISTÊNCIA DE ESTADO\nO ambiente mantém o estado\ndos objetos interativos

note right of Peixe: TYPING\nPeixe tem tipo específico\n(tipo: String) definido

@enduml
```