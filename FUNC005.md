# Funcionalidade

* **FUNC005** : Manter Fotos

# Perfis com acesso à funcionalidade

* Administrador
* Usuário

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 1: Adicionar uma nova foto

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>E        </b>que desejo adicionar uma nova foto ao álbum
<b>Quando   </b>seleciono um arquivo de imagem (<a href="../wiki/RN008">RN008</a>)
<b>E        </b>pressiono a opção Upload
<b>Então    </b>me mantenho na <a href="../wiki/FUNC005">FUNC005</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG020</a> é exibida
</pre>

## Cenário 2: O usuário não escolheu um arquivo para fazer o upload

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>E        </b>que desejo adicionar uma nova foto ao álbum
<b>Quando   </b>não seleciono um arquivo de imagem
<b>E        </b>pressiono a opção Upload
<b>Então    </b>me mantenho na <a href="../wiki/FUNC005">FUNC005</a>
<b>E        </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG022</a> é exibida
</pre>

## Cenário 3: Fazer o download da foto

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>E        </b>que desejo fazer o download de uma foto no álbum
<b>Quando   </b>clico na imagem OU no link com o título da foto (<a href="../wiki/TL005">Itens 3.1 ou 3.2, TL005</a>)
<b>Então    </b>o download da imagem selecionada é feito pelo browser
</pre>

## Cenário 4: O usuário decide modificar o título da imagem

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o título da foto é exibida (<a href="../wiki/TL005">Item 4, TL005</a>)
<b>E        </b>preencho o título com dados válidos (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção editar
<b>Então    </b>me mantenho na <a href="../wiki/FUNC005">FUNC005</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG023</a> é exibida
</pre>

## Cenário 5: O usuário não informou dados no título da imagem

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o título da foto é exibida (<a href="../wiki/TL005">Item 4, TL005</a>)
<b>E        </b>deixo vazio os campos obrigatórios do formulário (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção editar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 6: O usuário informou dados inválidos no título da imagem

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o título da foto é exibida (<a href="../wiki/TL005">Item 4, TL005</a>)
<b>E        </b>informo dados inválidos no título da imagem (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção editar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG015</a> é exibida
</pre>

## Cenário 7: Excluir uma foto

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>Quando   </b>pressiono a opção excluir em um dos cartões
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL005">Item 5, TL005</a>)
<b>E        </b>pressiono a opção Sim
<b>Então    </b>volto para a tela principal da <a href="../wiki/FUNC005">FUNC005</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG021</a> é exibida
</pre>

## Cenário 8: Excluir uma foto

<pre>
<b>Dado     </b>que estou visualizando as fotos de um álbum (<a href="../wiki/FUNC004">Cenário 7, FUNC004</a>)
<b>Quando   </b>pressiono a opção excluir em um dos cartões
<b>E        </b>uma janela de confirmação de operação é exibida (<a href="../wiki/TL005">Item 5, TL005</a>)
<b>E        </b>pressiono a opção Não
<b>Então    </b>volto para a tela principal da <a href="../wiki/FUNC005">FUNC005</a>
<b>E        </b>a foto não foi excluída
</pre>

[<< Página Inicial](../wiki)