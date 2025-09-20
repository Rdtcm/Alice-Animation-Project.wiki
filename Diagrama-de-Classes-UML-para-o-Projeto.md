```mermaid
classDiagram
    class Personagem {
      <<abstract>>
      - String nome
      - double posicaoX
      - double posicaO
      - double posicaoZ
      + <<abstract>> void mover()
      + <<abstract>> void falar()
    }

    class Lara {
      - List~String~ inventario
      + void mover()
      + void falar()
      + void inventar()
    }

    class Boris {
      - int nivelBateria
      - String dadosColetados
      + void mover()
      + void falar()
      + void coletarDados()
      + void filtrarAgua()
    }

    class Morador {
      - int idade
      - String ocupacao
      + void mover()
      + void falar()
      + void ajudar()
    }

    class Rio {
      - int nivelPoluicao
      - boolean aguaLimpa
      + int getNivelPoluicao()
      + void setNivelPoluicao(int nivel)
      + void atualizarEstado()
    }

    class SistemaFiltragem {
      - double eficiencia
      + void ativar()
      + void filtrar()
    }

    class Ambiente {
      - List~Objeto~ objetos
      + void adicionarObjeto()
      + void removerObjeto()
    }

    Personagem <|-- Lara
    Personagem <|-- Boris
    Personagem <|-- Morador

    Lara --|> Rio : interage
    Boris --|> Rio : interage
    Boris --|> SistemaFiltragem : usa
    Ambiente --* Rio : contém
    Ambiente --* SistemaFiltragem : contém```