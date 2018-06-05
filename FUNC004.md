# Funcionalidade

* **FUNC004** : Manter Álbuns

# Perfis com acesso à funcionalidade

* Administrador
* O Próprio Usuário

# Cenários

Nesta seção serão detalhados os comportamentos, em forma de cenários elencados para a funcionalidade.

## Cenário 1: Criar um novo álbum

<pre>
<b>Dado     </b>que desejo criar um novo álbum
<b>Quando   </b>informo um nome válido (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>pressiono a opção adicionar
<b>Então    </b>me mantenho na <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG016</a> é exibida
</pre>

## Cenário 2: O usuário não informou dados nos campos obrigatórios do formulário para criar um novo álbum

<pre>
<b>Dado     </b>que desejo criar um novo álbum
<b>Quando   </b>deixo vazio os campos obrigatórios do formulário (ou insiro apenas espaços em branco nos respectivos campos)
<b>E        </b>pressiono a opção adicionar
<b>Então    </b>a mensagem de erro <a href="../wiki/Mensagens-da-Aplicação">MSG003</a> é exibida
</pre>

## Cenário 3: Modificar um álbum

<pre>
<b>Dado     </b>que estou em meus álbuns (<a href="../wiki/FUNC004">FUNC004</a>)
<b>Quando   </b>pressiono a opção editar em um dos cartões
<b>E        </b>uma janela com um formulário para modificar o álbum selecionado é exibida
<b>E        </b>preencho o nome com dados válidos (<a href="../wiki/RN003">RN003</a>)
<b>E        </b>escolho o tipo de evento da lista (<a href="../wiki/RN007">RN007</a>)
<b>E        </b>pressiono a opção editar
<b>Então    </b>me mantenho na <a href="../wiki/FUNC004">FUNC004</a>
<b>E        </b>a mensagem de sucesso <a href="../wiki/Mensagens-da-Aplicação">MSG018</a> é exibida
</pre>

[<< Página Inicial](../wiki)