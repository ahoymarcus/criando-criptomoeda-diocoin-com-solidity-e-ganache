# Criando sua Primeira Criptomoeda da Rede Ethereum - desafio 2
 
Olá, este é o meu repositório para o segundo desafio do bootcamp "Binance - Blockchain Developer with Solidity 2025" da Dio.me! 

<br>

## Entendendo o Problema

Este laboratório do prof. Cassiano Peres tem como objetivo apresentar a criação de uma Criptomoeda, utilizando a linguagem de programação Solidity e o uso de Smart Contracts, tomando como base o contexto do blockchain da Ethereum. 


A ideia do professor é a de basear esta operação nos padrões ERC-20 da rede Ethereum. Ademais, o professor Cassiano pretende também apresentar algumas tecnologias para desenvovimento como:

- **Truffle**
- **Ganache**
- **Remix IDE**
- **Metamask**


Em termos do desenvolvimento das funcionalidades deste laboratório, o professor seguiu o seguinte caminho:

1. Implementar o token ERC-20
2. Publicação na blockchain
3. Testar o recebimento e o envio de transações


<br>

### Preparando o Ambiente do Laboratório

Em termos da preparação do ambiente do laborátorio, o primeiro passo é fazer a instalação e a configuração do Metamask, uma vez que esta ferramenta será resposável por fazer a interconexão, de um lado, entre o ambiente online da IDE Remix para o desenvolvimento com a linguagem Solidity e, do outro lado, no computador local executando a ferramenta Ganache, que estará gerenciando o blockchain localmente.


O **Metamask** é uma carteira de criptomoedas não custodiada, que é capaz de guardar moedas, além de realizar envios e trocas de recursos digitais. Além disso, o Metamask é capaz de acessar de forma descentralizada à web (Web 3), permitindo se fazer uso de recursos como DeFi, NFT marketplaces, etc.


Observe ainda que o Metamask pode ser instalado como uma extensão do browser (Chrome, Firefox, Brave, etc.), está disponível para dispositivos móveis, possui suporte para trabalhar de forma integrada com a Ethereum Virtual Machine (EVM), além de operar um sistema de segurança local para restringir o acesso às chaves privadas das contas.


Ele trabalha usando a chaves criptográficas assimétricas, sendo que a **Chave Privada** é o ponto principal de toda a funcionalidade, uma vez que é nela que está baseada a identificação da carteira e do seu endereço de conexão pela rede descentralizada do blockchain.

![metamask-cryptowallet-browser-extension](./public/metamask-cryptowallet-browser-extension.png)


<br>

> [!NOTE]
> A **Web 3.0** é conhecida como a próxima iteração na evolução da Internet, pois se a Web 1.0 era marcada pela conexão de recursos básicos online através da grande rede, e a Web 2.0 seria a evolução da grande rede revolvendo em torno das grandes empresas provedoras de recursos, a Web 3.0 já se apresentaria com uma arquitetura descentralizada e com a implementação de uma série de tecnologias disruptivas como, a Blockchain, a Inteligência Artificial e a Internet das Coisas (IoT).


<br>

Assim, continuando a preparação do ambiente de desenvolvimento, para preparar a máquina local para gerenciar uma rede simulada de blockchain será usada a ferramenta **Ganache**, que é definida como um ambiente local ou personalizado para uma rede blockchain Ethereum, usada por desenvolvedores para implementar e testar aplicações descentralizadas (também conhecidas como DApps), além de possibilitar o teste também de vários parâmetros para a rede descentralizada e para a transações das contas.

![ganache-local-blockchain-testing-environment-from-truffle](./public/ganache-local-blockchain-testing-environment-from-truffle.png) 


<br>

Nesse sentido, a ferrameta Ganache simula uma rede Ethereum privada que, entre outras coisas, permite a flexibilização do uso das transações, uma vez que permite a customização pelo desenvolvedor de importantes recursos da rede Ethereum como a validação dos blocos da blockchain e dos custos relacionados aos incentivos ou **gas** para a validação daqueles mesmos blocos.  


Observe que a ferramenta Ganache faz parte de uma plataforma de desenvolvimento para aplicações descentralizadas (DApps), a [Truffle](https://archive.trufflesuite.com/) que é mantida pela empresa ConsenSys, de modo que os três módulos/componentes principais seriam:

1. **Truffle**: a ferramenta principal de gerencimento e de implementação das DApps.
2. **Ganache**: o blockchain local de testes
3. **Drizzle**: uma biblioteca front-end para a construção de interfaces


<br>

Na imagem abaixo, vemos como fazer a configuração da conexão do Metamask ao blockchain de teste local rodando com o Ganache:

![configurando-a-conexao-da-ferramenta-metamask-no-blockchain-local-de-teste-do-ganache](./public/configurando-a-conexao-da-ferramenta-metamask-no-blockchain-local-de-teste-do-ganache.png) 


<br>

Finalmente, o passo final como completar a integração do ambiente de desenvolvimento local com a IDE Remix online pode ser feito deretamente na plataforma da IDE, mais especificamente na aba de **Deploy & Run Transactions**, na caixa de texto **Environment**, onde podemos fazer a escolha de configuração para **Injected Provider - Metamask**, o que automaticamente integra e chama a interface do Metamask, como pode ser visto na imagem abaixo:

![integrando-a-ide-remix-online-com-o-metamask-no-ambiente-local](./public/integrando-a-ide-remix-online-com-o-metamask-no-ambiente-local.png)


<br>

## Criando uma Criptomoeda Customizada com Solidity na IDE Remix Online

Depois de preparado todo o ambiente de desenvolvimento, englobando o gerenciamento do blockchain local de teste com o Ganache e de usar a ferramenta de gerenciamento de transações Metamask para se conectar à ferramenta de desenvolvimento e de deploy na Internet, a Remix IDE, podemos partir para a construção do smart contract que gerará a moeda customizada com a linguagem de programação Solidity.


Lembramos, aqui, que os **Smart Contracts** são uma solução iniciada com a rede de blockchain Ethereum, que além de sua moeda nativa, a **ETH**, possui nativamente a capacidade de gerenciar recursos distribuídos em sua rede por meio da sua máquina virtual própria, conhecida como Ethereum Virtual Machine (EVM).


Assim, nesse ambiante virtual que roda com a EVM é possível o desenvolvimento de uma infinidade de soluções, sendo os **smart contracts** um dos principais recursos ou ativos existentes nesse ecossistema. 


De forma geral, as possibilidades abertas para a aplicação desses smart contracts é realmente enorme, podendo ir desde o contexto das finanças com a realização de transações ou pela criação de ativos financeiros (Crytocoins e Tokens), podendo passar pelos mais diversos tipos de soluções que possam se beneficiar de um ambiente totalmente descentralizado para operação: **crowdfunding**, **rastreabilidade de ativos**, **NFT**, **votação**, etc.   


Nesse sentido, para aumentar a portabilidade entre as operações do mundo real e dos modelos de negócio que estão sendo modelados virtualmente e assim, ampliar o alcance das transações sendo criadas, é que a rede Ethereum definiu padrões ou **Request for Comment** para a definição dos smart contracts em sua rede, sendo o padrão **ERC-20** ou padrão para **Tokens Fungíveis** uns de seus mais importantes padrões usados na gestão dos smart contracts.


Assim, ao serem seguidos os padrões da **ERC-20** é possível serem atendidas as cláusulas e os requisitos para que tokens e interações geradas possam ser aceitas de maneira universal dentro da rede de blockchain Ethereum, sendo que o padrão ERC-20, especificamente, é o padrão voltado para ativos virtuais que são

1. **Fungíveis**
2. **Transferíveis**
3. **De base monetária fixada**


<br>

Em termos técnicos, vemos que esse padrão apresenta também elementos diretivos para a programação dos tokens gerados através de **Getters**, **Setters**, **Funções** e **Eventos**, como podemos ver na criação da moeda customizada de teste **DIOCoin** pelo prof. Cassiano Peres:

```
// SPDX-Licence-Identifier: GPL-3.0

pragma solidity ^0.8.0;

interface IERC20 {
    
    // getters
    function totalSupply() external view returns (uint256);
    function balanceOf (address account) external view returns (uint256);
    function allowance (address owner, address spender) external view returns (uint256);
    
    // setters
    function transfer (address recipient, uint256 amount) external returns (bool);
    function approve (address spender, uint256 amount) external returns (bool);
    function transferFrom (address sender, address recipient, uint256 amount) external returns (bool);

    event Transfer (address indexed from, address indexed to, uint256 value);
    event Approval (address indexed owner, address indexed spender, uint256); 
}


contract DIOCoin is IERC20 {

    string public constant name = "DIO Coin";
    string public constant symbol = "DIO";
    uint8 public constant decimals = 18;

    mapping (address => uint256) balances;
    mapping (address => mapping (address=>uint256)) allowed;

    uint256 totalSupply_ = 10 ether;

    constructor () {
        balances[msg.sender] = totalSupply_;
    }

    function totalSupply() public override view returns (uint256) {
        return totalSupply_;
    }

    function balanceOf (address tokenOwner) public override view returns (uint256) {
        return balances[tokenOwner];
    }

    function transfer (address receiver, uint256 numTokens) public override returns (bool) {
        require (numTokens <= balances[msg.sender]);
        
        balances[msg.sender] = balances[msg.sender] - numTokens;
        balances[receiver] = balances[receiver] + numTokens;
        
        emit Transfer (msg.sender, receiver, numTokens);

        return true;
    }

    function approve (address delegate, uint256 numTokens) public override returns (bool) {
        allowed[msg.sender][delegate] = numTokens;
        
        emit Approval (msg.sender, delegate, numTokens);

        return true;
    }

    function allowance (address owner, address delegate) public override view returns (uint) {
        return allowed[owner][delegate];
    }

    function transferFrom (address owner, address buyer, uint256 numTokens) public override returns (bool) {
        require (numTokens <= balances[owner]);
        require (numTokens <= allowed[owner][msg.sender]);

        balances[owner] = balances[owner] - numTokens;
        allowed[owner][msg.sender] = allowed[owner][msg.sender] - numTokens;
        balances[buyer] = balances[buyer] + numTokens;

        emit Transfer (owner, buyer, numTokens);

        return true;
    }
}
```

<br>

Assim, vemos no início do script acima a declaração da **interface** com a importação das instruções básicas do ERC-20, estas mesmas instruções que são então modeladas na segunda parte do script, na medida em que o smart contract que cria a moeda customizada é criada, como podemos ver na imagem abaixo em que o ambiente de desenvolvimento da Remix IDE registras as transações de:

- Criação do smart contract
- Apresentação to Total Supply de moedas DIOCoin
- Apresentação do símbolo definido para a criptomoeda
- Apresentação do nome da moeda criada
- Apresentação do total de casas decimais definidos para uso com a criptomoeda

![imagem-da-interacao-com-a-criptomoeda-criada-pela-ide-remix-online](./public/imagem-da-interacao-com-a-criptomoeda-criada-pela-ide-remix-online.png)


<br>

E, a seguir, vemos na próxima imagem todo o ambiente de integração usado para o desenvolvimeto das transações blockchain com a rede Ethereum:

![criacao-do-smart-contract-diocoin-com-ide-remix-metamask-e-ganache](./public/criacao-do-smart-contract-diocoin-com-ide-remix-metamask-e-ganache.png)


<br>

## Outros links:

 - [linkedin:] https://www.linkedin.com/in/marcus-vinicius-richa-183104199/
 - [Github:] https://github.com/ahoymarcus/
 - [My Old Web Portfolio:] https://redux-reactjs-personal-portfolio-webpage-version-2.netlify.app/



