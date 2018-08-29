A dinâmica molecular será rodada usando a extensão QwikMD to VMD, que faz conexão com o NAMD. 
Após carregar o arquivo PDB no QwikMD, foram realizadas as verificações estruturais (via Structure Manipulation) e feitas as seguintes correções: 
* Removidas as duas moléculas de tampão (2-(N-MORPHOLINO)-ETHANESULFONIC ACID, representada pelo símbolo MES no arquivo PDB) que foram cristalizadas, mas que não tem importância biológica
* Modificado o nome do íon cloreto de CL para Chloride, pois aparentemente o NAMD/VMD reclamou do nome CL que veio originalmente no arquivo PDB
* Inserido o arquivo de topologia+parametrização para o ligante clorambucila (CLB, como no código PDB).   
    * Para gerar esse arquivo, primeiro os arquivos de topologia e parametrização foram gerados separados, usando o CHARMM-GUI. Atenção nesta etapa, pois o CHARMM-GUI gera por default o nome LIG para o seu ligante. Se, como neste caso (cujo ligante é chamado CLB), o ligante possuir um nome diferente no PDB, o NAMD não reconhecerá os dois como a mesma coisa e não conseguirá implementar a parametrização do ligante. 
    * Esses arquivos foram então concatenados em um único arquivo (.str), adicionado à biblioteca de parametrização do NAMD (usando a opção "Add param")
 