<p align="center">
  <img src="assets/header.svg" alt="Better Copper Golems: Golens de Cobre mais inteligentes" width="100%">
</p>

> [!NOTE]
> **Em breve.** O código-fonte e o download do mod ainda não foram publicados. Eles chegam aqui assim que a versão estiver pronta.

## Sobre

**Better Copper Golems** é um mod [Fabric](https://fabricmc.net/) para **Minecraft Java 26.3** que deixa os Golens de Cobre muito mais espertos na hora de organizar itens. Eles lembram onde as coisas ficam, levam cada item para o lugar certo, cuidam das fornalhas e mantêm os baús arrumados.

O mod roda no servidor e foi feito para ser leve, inclusive em computadores mais simples.

## O que o mod faz

### 🧠 Memória
- O golem lembra dos baús que abriu e do último lugar onde guardou cada item.
- Golens próximos compartilham o que sabem entre si.
- A memória fica salva no mundo: sair e voltar ao jogo não apaga nada.

### 📦 Armazenamento inteligente
- Cada item vai primeiro para um baú que já tem o mesmo item, completando as pilhas existentes.
- Sem baú com o mesmo item, ele procura um com itens **parecidos**: troncos com troncos, minérios com minérios, lingotes com lingotes.
- **Barris** funcionam como baús. Peixes, varas de pesca e baldes vão para eles primeiro.
- **Estantes cinzeladas** recebem livros, e **vasos decorados** recebem o item que já guardam.
- **Sacolas** são entendidas: o item entra numa sacola que já tem o mesmo item, e as sacolas deixadas no baú de cobre são esvaziadas.

### 🏷️ Etiquetas com moldura
Coloque uma moldura com um item num baú. A partir daí aquele baú passa a receber só os itens mostrados nas molduras presas nele, e esses itens vão para lá primeiro.

### 🔥 Fornalhas
- Abastece com carvão toda fornalha, fornalha potente ou defumador que estiver com pouco combustível.
- Leva minérios para a fornalha potente e comida crua para o defumador, sem nunca derreter ferramentas, armaduras ou itens encantados.
- Recolhe o que ficou pronto em fornalhas paradas.

### 🧹 Baús arrumados
Sempre que guarda algo num baú, o golem junta as pilhas incompletas e põe os itens em ordem, com o mesmo tipo lado a lado.

### 🔁 Sem vai-e-volta
Se um item não tem lugar em nenhum baú da área, o golem não fica levando e trazendo de volta: ele espera e tenta de novo depois, com intervalos cada vez maiores.

### 📚 Bônus: nome dos livros
Olhe para um livro numa estante cinzelada e o nome dele aparece acima da barra de itens. Livros encantados mostram os encantamentos, e livros assinados mostram título e autor.

## Requisitos

| | |
|---|---|
| Minecraft | Java Edition 26.3 |
| Mod loader | Fabric Loader 0.20.1 ou mais novo |
| Dependência | Fabric API para 26.3 |
| Java | 25 |

## Download

Em breve, na página de [Releases](../../releases).

## Licença

Distribuído sob a [licença MIT](LICENSE).

<p align="center">
  <img src="assets/footer.svg" alt="Feito por João (jvmaia2021) · Licença MIT" width="100%">
</p>
