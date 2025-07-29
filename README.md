// Classe que representa uma pergunta do quiz
class Pergunta {
  constructor(
    public pergunta: string,         // Texto da pergunta
    public opcoes: string[],         // Lista de opções de resposta
    public respostaCorreta: number   // Índice da resposta correta (0-based)
  ) {}
}

// Classe que representa um tema do quiz, que contém várias perguntas
class Tema {
  constructor(
    public nome: string,             // Nome do tema
    public perguntas: Pergunta[]     // Array de perguntas relacionadas a este tema
  ) {}
}

//  Tema 1: Cinema Clássico
const cinemaClassico = new Tema(" Tema 1: Cinema Clássico", [
  new Pergunta("Qual é o nome do navio no filme \"Titanic\"?", ["Queen Mary", "Titanic", "Britannic", "Poseidon"], 1),
  new Pergunta("Quem interpreta Forrest Gump?", ["Brad Pitt", "Tom Cruise", "Tom Hanks", "Leonardo DiCaprio"], 2),
  new Pergunta("Em que ano foi lançado \"O Poderoso Chefão\"?", ["1972", "1980", "1965", "1990"], 0),
  new Pergunta("Qual diretor é conhecido por \"Psicose\" e \"Os Pássaros\"?", ["Stanley Kubrick", "Alfred Hitchcock", "Steven Spielberg", "Francis Ford Coppola"], 1),
  new Pergunta("\"Casablanca\" se passa durante qual guerra?", ["Primeira Guerra Mundial", "Guerra Fria", "Segunda Guerra Mundial", "Guerra do Vietnã"], 2),
  new Pergunta("Quem é o vilão em \"O Silêncio dos Inocentes\"?", ["Hannibal Lecter", "Norman Bates", "Darth Vader", "Jack Torrance"], 0),
  new Pergunta("Qual filme tem a frase \"Frankly, my dear, I don't give a damn\"?", ["Casablanca", "E o Vento Levou", "Cidadão Kane", "Ben-Hur"], 1),
  new Pergunta("\"A Noviça Rebelde\" é ambientado em qual país?", ["Alemanha", "França", "Áustria", "Suíça"], 2),
  new Pergunta("Quantos filmes compõem a trilogia original de Star Wars?", ["3", "4", "6", "9"], 0),
  new Pergunta("Qual filme venceu o Oscar de Melhor Filme em 1994?", ["Um Sonho de Liberdade", "Forrest Gump", "Pulp Fiction", "Quatro Casamentos e um Funeral"], 1),
]);

//  Tema 2: Literatura e Livros Famosos
const literatura = new Tema("Tema 2: Literatura e Livros Famosos", [
  new Pergunta("Quem escreveu \"Dom Quixote\"?", ["William Shakespeare", "Miguel de Cervantes", "Camões", "Machado de Assis"], 1),
  new Pergunta("Personagem principal de \"O Pequeno Príncipe\":", ["Um aviador", "Um rei", "Um menino de outro planeta", "Um cientista"], 2),
  new Pergunta("Autor de \"1984\" e \"A Revolução dos Bichos\":", ["George Orwell", "Aldous Huxley", "Ray Bradbury", "Arthur C. Clarke"], 0),
  new Pergunta("Em qual país nasceu Harry Potter?", ["EUA", "Inglaterra", "Escócia", "Irlanda"], 1),
  new Pergunta("Personagem que vive em Baker Street, 221B:", ["Dr. House", "Sherlock Holmes", "James Bond", "Hercule Poirot"], 1),
  new Pergunta("\"Romeu e Julieta\" é uma obra de:", ["Victor Hugo", "William Shakespeare", "Dante Alighieri", "Oscar Wilde"], 1),
  new Pergunta("Qual dessas é uma obra de Machado de Assis?", ["Iracema", "Dom Casmurro", "Senhora", "O Guarani"], 1),
  new Pergunta("Livro onde animais assumem o controle de uma fazenda:", ["A Revolução dos Bichos", "A Ilha do Dr. Moreau", "O Senhor das Moscas", "Moby Dick"], 0),
  new Pergunta("Quem é o autor de \"As Crônicas de Nárnia\"?", ["C.S. Lewis", "J.K. Rowling", "Tolkien", "Rick Riordan"], 0),
  new Pergunta("Nome do detetive criado por Agatha Christie:", ["Sherlock Holmes", "Poirot", "Dupin", "Watson"], 1),
]);

//  Tema 3: Curiosidades Gerais
const curiosidades = new Tema(" Tema 3: Curiosidades Gerais", [
  new Pergunta("Qual é o maior animal terrestre?", ["Elefante-africano", "Urso-pardo", "Rinoceronte", "Girafa"], 0),
  new Pergunta("Qual é o metal líquido à temperatura ambiente?", ["Ferro", "Mercúrio", "Prata", "Estanho"], 1),
  new Pergunta("Quantos planetas existem no sistema solar (oficialmente)?", ["8", "9", "7", "10"], 0),
  new Pergunta("Em que país se localiza a Torre Eiffel?", ["Itália", "França", "Inglaterra", "Alemanha"], 1),
  new Pergunta("Qual é o menor osso do corpo humano?", ["Esterno", "Fêmur", "Estribo", "Rádio"], 2),
  new Pergunta("Qual gás os humanos respiram?", ["Hidrogênio", "Gás Carbônico", "Oxigênio", "Nitrogênio"], 2),
  new Pergunta("O Sol é uma:", ["Estrela", "Planeta", "Lua", "Galáxia"], 0),
  new Pergunta("Qual país tem o formato de uma bota?", ["Grécia", "Espanha", "Itália", "México"], 2),
  new Pergunta("Qual é a capital da Austrália?", ["Sydney", "Melbourne", "Canberra", "Brisbane"], 2),
  new Pergunta("Quem pintou a \"Mona Lisa\"?", ["Van Gogh", "Leonardo da Vinci", "Picasso", "Michelangelo"], 1),
]);

//  Tema 4: Jogos e Cultura Gamer
const jogos = new Tema(" Tema 4: Jogos e Cultura Gamer", [
  new Pergunta("Qual personagem é conhecido por resgatar princesas em jogos?", ["Sonic", "Mario", "Link", "Donkey Kong"], 1),
  new Pergunta("\"The Legend of Zelda\" é exclusivo de qual empresa?", ["Sony", "Microsoft", "Nintendo", "Sega"], 2),
  new Pergunta("Em \"Minecraft\", o que explode quando se aproxima de você?", ["Creeper", "Zumbi", "Slime", "Esqueleto"], 0),
  new Pergunta("Qual é o nome do criador do jogo \"Tetris\"?", ["Alexey Pajitnov", "Shigeru Miyamoto", "Markus Persson", "Gabe Newell"], 0),
  new Pergunta("O jogo \"Among Us\" se passa em:", ["Um castelo", "Uma nave espacial", "Um navio pirata", "Uma prisão"], 1),
  new Pergunta("Qual é a arma inicial clássica em \"Counter-Strike\"?", ["AK-47", "Glock", "Desert Eagle", "UMP"], 1),
  new Pergunta("Personagem principal da série \"Halo\":", ["Master Chief", "Shepard", "Samus", "Kratos"], 0),
  new Pergunta("Jogo onde se usa cartas para batalhar:", ["League of Legends", "Clash Royale", "Fortnite", "Valorant"], 1),
  new Pergunta("Qual desses é um battle royale?", ["GTA V", "The Sims", "Fortnite", "FIFA"], 2),
  new Pergunta("No universo de \"Pokémon\", o Pikachu é de qual tipo?", ["Fogo", "Voador", "Elétrico", "Planta"], 2),
]);

// Array com todos os temas disponíveis no quiz
const listaTemas: Tema[] = [cinemaClassico, literatura, curiosidades, jogos];

/**
 * Função que executa o quiz para o tema passado como parâmetro.
 * Exibe as perguntas, captura as respostas do usuário e calcula a pontuação.
 * @param tema Tema selecionado para o quiz
 */
function executarQuiz(tema: Tema): void {
  let pontuacao = 0;

  for (let i = 0; i < tema.perguntas.length; i++) {
    const p = tema.perguntas[i];

    // Monta o texto da pergunta com as opções formatadas (A), (B), (C), (D)
    const textoPergunta = `${i + 1}. ${p.pergunta}\n` +
      p.opcoes.map((op, idx) => `${String.fromCharCode(65 + idx)}) ${op}`).join('\n');

    // Solicita resposta do usuário via prompt
    const respostaUsuario = prompt(`${textoPergunta}\n\nDigite a letra da opção correta:`);

    if (respostaUsuario) {
      // Converte a letra digitada para índice numérico (A=0, B=1, ...)
      const indiceEscolhido = respostaUsuario.trim().toUpperCase().charCodeAt(0) - 65;

      if (indiceEscolhido === p.respostaCorreta) {
        alert(" Resposta correta!");
        pontuacao++;
      } else {
        alert(` Resposta errada. A correta era: ${String.fromCharCode(65 + p.respostaCorreta)}) ${p.opcoes[p.respostaCorreta]}`);
      }
    } else {
      alert(" Nenhuma resposta foi fornecida.");
    }
  }

  // Mostra a pontuação final ao usuário
  alert(` Quiz finalizado! Sua pontuação: ${pontuacao} de ${tema.perguntas.length}`);
}

// Variável para armazenar a opção escolhida pelo usuário
let opcao: number;

/**
 * Função que exibe o menu para escolher o tema e valida a entrada
 */
function escolherumTema(): number {
  const mensagem =
    'Escolha um dos Temas:\n' +
    '1 ->  Tema 1: Cinema Clássico\n' +
    '2 ->  Tema 2: Literatura e Livros Famosos\n' +
    '3 ->  Tema 3: Curiosidades Gerais\n' +
    '4 ->  Tema 4: Jogos e Cultura Gamer\n' +
    '5 -> SAIR';

  let op: number = Number(prompt(mensagem)!);

  while (isNaN(op) || op < 1 || op > 5) {
    alert('Opção inválida. Tente novamente.');
    op = Number(prompt(mensagem)!);
  }

  return op;
}

// Loop principal que mantém o quiz ativo até o usuário escolher sair
do {
  opcao = escolherumTema();

  if (opcao >= 1 && opcao <= 4) {
    const temaSelecionado = listaTemas[opcao - 1];
    alert(` Você escolheu: ${temaSelecionado.nome}`);
    executarQuiz(temaSelecionado);
  } else if (opcao === 5) {
    alert(" Encerrando... Obrigado por jogar!");
  }

} while (opcao !== 5);
