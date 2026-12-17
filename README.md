Raiz — Finanças Pessoais
Documentação Oficial do Projeto (README.md)

Painel web para organizar ganhos, acompanhar despesas e visualizar a evolução da sua reserva e das suas metas financeiras.
O Raiz é uma aplicação simples e responsiva, feita para ajudar no planejamento financeiro mensal. Cadastre seus ganhos e despesas, acompanhe quanto sobra no mês e registre seus aportes em um só lugar.

1. Recursos
    •	Dashboard financeiro: visão geral de receitas, despesas, sobra mensal e comprometimento da renda.
    •	Ganhos e benefícios: edição de salário, benefícios, rendas adicionais e entradas extraordinárias.
    •	Gerenciamento de gastos: cadastro, edição, exclusão, categorização e acompanhamento de status dos lançamentos.
    •	Reserva financeira: registro de aportes mensais e acompanhamento do saldo acumulado.
    •	Metas e lazer: planejamento de aportes para objetivos e distribuição da sobra mensal.
    •	Histórico mensal: consulta e comparação dos registros por período.
    •	Exportação: download do resumo financeiro em CSV e backup completo em JSON, com opção de restauração.
    •	Tema escuro: interface com paleta em preto, roxo e azul, adaptável a diferentes tamanhos de tela.

2. Armazenamento e privacidade
    Os dados são armazenados localmente no navegador por meio de localStorage. Eles não são enviados a um servidor e cada navegador mantém seu próprio histórico.
    Isso significa que os dados ficam associados ao navegador, ao perfil e ao endereço do site utilizados. Eles não são compartilhados entre dispositivos nem sincronizados entre pessoas. Limpar os dados do navegador pode apagá-los. Para guardar uma cópia ou transferir o histórico, use Baixar backup JSON e Restaurar backup JSON.
    Em dispositivos compartilhados, cada pessoa deve usar um perfil de navegador separado para manter os dados isolados.

3. Executar localmente
    Abra o arquivo index.html em um navegador moderno. Para uma experiência mais consistente, publique o projeto no GitHub Pages e acesse o endereço HTTPS gerado.

4. Tecnologias
    •	HTML
    •	CSS
    •	JavaScript
    •	LocalStorage API

5. Estrutura do projeto
    Arquivo / Item	Descrição

  ├── index.html	Estrutura da aplicação
  ├── styles.css	Estilos, responsividade e temas
  ├── app.js	Telas, cálculos, gráficos e persistência local
  └── README.md	Documentação do projeto

OBSERVAÇÃO
O Raiz é uma ferramenta de organização e simulação. Os valores e projeções dependem dos dados informados pela pessoa usuária e não substituem orientação financeira profissional.
