# 🚀 GalaxyTours - Site Responsivo

Sobre o Projeto:
O GalaxyTours é um site fictício de uma agência de turismo espacial. Inicialmente, o layout foi desenvolvido apenas para telas grandes (desktop), o que causava problemas de visualização em dispositivos menores, como tablets e smartphones.

O objetivo deste projeto foi tornar o site **TOTALMENTE** responsivo, garantindo uma boa experiência de usuário em qualquer tamanho de tela.

Tecnologias Utilizadas:
- HTML5 → Estrutura da página  
- CSS3 → Estilização e responsividade  
- Flexbox → Organização do header  
- CSS Grid → Layout dos pacotes de viagem  
- Media Queries → Adaptação para diferentes dispositivos  
- JavaScript (básico) → Apenas para estrutura do projeto (não utilizado na responsividade)


Problema Encontrado:
- O site funcionava bem em desktop, mas:
  - Layout quebrava em telas menores  
  - Elementos ficavam espremidos  
  - Grid com 3 colunas não se adaptava  
  - Header não reorganizava corretamente  
  - Informações desnecessárias ocupavam espaço no mobile  



Solução Implementada:

A responsividade foi resolvida utilizando Media Queries.

- Tablet (até 768px)
- O grid de pacotes foi ajustado de:
  - 3 colunas para 2 colunas

css:
.grid-pacotes {
  grid-template-columns: repeat(2, 1fr);
}