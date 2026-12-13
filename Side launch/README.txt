LANCAMENTO LATERAL DE CASCO - SIMULACAO SIMPLIFICADA DE HEAVE E ROLL
=====================================================================

Este programa le um casco em formato STL e simula o que acontece quando ele e
lancado de lado ao mar, descendo por uma rampa: o movimento vertical do centro
de gravidade (heave) e a banda (roll) ao longo do tempo.


1. ARQUIVOS
-----------
side_launch.py     Simulador. Le o STL e mostra os graficos e os resultados.
hull_40m.stl       Casco de exemplo (navio de 40 x 8 x 4 m).

Requisitos: Python 3, numpy e matplotlib (o Google Colab ja traz tudo).


2. COMO USAR NO GOOGLE COLAB
----------------------------
1) No painel de arquivos (a esquerda), envie para /content/ os arquivos
   side_launch.py e o STL do casco (hull_40m.stl).
2) Confira o nome do STL no topo do side_launch.py (o Linux diferencia
   maiusculas de minusculas). Hoje esta assim:

       STL_FILE = "/content/Hull_40m.stl"

   Se o arquivo enviado se chama hull_40m.stl, mude para esse nome.
3) Numa celula, rode:

       %matplotlib inline
       %run /content/side_launch.py

   Os resultados aparecem em texto e os graficos logo abaixo da celula.
4) Para mudar parametros sem editar o arquivo, importe e chame main():

       import sys; sys.path.append("/content")
       import side_launch
       side_launch.main(["--mass", "90000", "--cg", "20", "0", "1.8"])

   Se alterar o arquivo depois de importar, reinicie o ambiente de execucao
   ou use importlib.reload(side_launch).

Se o grafico nao aparecer: rode %matplotlib inline em uma celula separada ou
use "Ambiente de execucao > Reiniciar sessao" e rode tudo de novo.


3. COMO USAR NO COMPUTADOR (TERMINAL)
-------------------------------------
    pip install numpy matplotlib
    python3 side_launch.py --stl hull_40m.stl

Exemplos:
    python3 side_launch.py --stl hull_40m.stl --mass 90000 --cg 20 0 1.8
    python3 side_launch.py --stl hull_40m.stl --ramp-angle 10 --ramp-length 20
    python3 side_launch.py --stl hull_40m.stl --no-plot


4. PESO E CENTRO DE GRAVIDADE
-----------------------------
No topo do side_launch.py:

    MASS = 100_000.0          # massa [kg]
    CG   = (20.0, 0.0, 1.6)   # (x, y, z) [m]

- x: posicao longitudinal, medida a partir da popa (no casco de exemplo,
     20 m = meio do casco).
- y: lado. 0 = no plano de simetria. Valor positivo = carga para boreste,
     o que gera banda estatica (casco adernado mesmo parado).
- z: altura do CG acima da quilha (no casco de exemplo a quilha esta em z = 0).
     Quanto MAIS ALTO o CG, MENOR o GM (estabilidade).

Tambem pode ser passado pela linha de comando: --mass 90000 --cg 20 0 1.8

Dica: se o programa avisar "GM <= 0", o casco e instavel (vai emborcar ou
adernar muito). Abaixe o CG (z) ou aumente a massa. Se avisar que o casco
afunda, a massa e maior do que a capacidade de flutuacao do casco.


5. TODOS OS PARAMETROS (topo do side_launch.py)
-----------------------------------------------
Arquivo e unidades
    STL_FILE                Caminho do STL.
    STL_SCALE               Fator de escala. Use 0.001 se o STL estiver em mm.

Massa e inercia
    MASS, CG                Ver secao 4.
    ROLL_GYRADIUS_FACTOR    Raio de giracao em roll = fator x boca (0.35).

Rampa
    RAMP_ANGLE_DEG          Inclinacao da rampa [graus]. O casco sai da rampa
                            ja adernado com esse angulo (boreste para baixo).
    RAMP_LENGTH             Distancia percorrida na rampa [m].
    RAMP_FRICTION           Coeficiente de atrito. Se tan(angulo) <= atrito,
                            o casco nao escorrega (o programa avisa).
    RAMP_EDGE_HEIGHT        Altura da ponta da rampa acima da agua [m],
                            medida no ponto mais baixo do casco.
    ROLL_RATE_EXIT          Velocidade de roll ao sair da rampa [rad/s].

Hidrodinamica (valores estimados, nao calibrados)
    RHO                     Densidade da agua [kg/m3].
    ADDED_MASS_HEAVE        Massa adicional em heave (fator x rho x volume).
    ADDED_INERTIA_ROLL      Inercia adicional em roll (fator x I44).
    HEAVE_CD                Arrasto quadratico em heave.
    ROLL_DAMPING_RATIO      Amortecimento linear em roll (fracao do critico).
    ROLL_CD                 Arrasto quadratico em roll.

Simulacao
    T_END                   Duracao simulada [s].
    DT                      Passo de tempo [s]. 0.01 e adequado.
    OUT_PREFIX              Prefixo do CSV de saida.

Opcoes de linha de comando equivalentes:
    --stl --scale --mass --cg X Y Z --ramp-angle --ramp-length --friction
    --edge-height --roll-rate-exit --t-end --dt --out --no-plot


6. COMO LER OS RESULTADOS
-------------------------
Antes da simulacao o programa imprime:
    - calado de equilibrio, area de linha d'agua (Awp) e GM;
    - periodos naturais de heave e de roll (se GM > 0);
    - velocidade do casco na ponta da rampa.

Depois da simulacao:
    first water contact      instante em que o casco toca a agua (t = 0 e a
                             saida da rampa);
    maximum roll             maior banda atingida [graus];
    minimum CG heave         altura minima do CG; negativo = CG abaixo da agua;
    maximum submerged volume pico de volume submerso (% do volume de equilibrio);
    final roll               banda no fim da simulacao.
    Avisos: casco emborcou (|roll| > 90 graus) ou afundou.

Graficos:
    1. Heave: altura do CG sobre a linha d'agua. A linha tracejada e a posicao
       de equilibrio.
    2. Roll em graus. Convencao: POSITIVO = BORESTE PARA BAIXO.
    3. Seis cortes da secao a meia-nau em instantes escolhidos (inicio, contato
       com a agua e instantes seguintes). Ponto vermelho = CG; faixa azul = agua.
       No grafico, a agua (e a rampa) ficam do lado direito (boreste, +y).

Arquivo gerado: <prefixo>_results.csv (padrao: launch_results.csv), com as
colunas t_s, heave_zCG_m, heave_vel_m_s, roll_deg, roll_rate_deg_s,
submerged_volume_m3. Nenhuma imagem e gravada em disco.


7. USAR OUTRO CASCO (SEU PROPRIO STL)
-------------------------------------
O STL precisa ser:
    - FECHADO (sem furos), de preferencia com as normais para fora (o programa
      corrige a orientacao se estiverem invertidas);
    - em METROS (senao ajuste STL_SCALE; ex.: 0.001 para milimetros);
    - com eixo x ao longo do comprimento, y para boreste e z para cima. O CG e
      informado nesse mesmo sistema de eixos, nao necessariamente com a quilha
      em z = 0.
Aceita STL binario e ASCII.


8. COMO O MODELO FUNCIONA (RESUMO)
----------------------------------
1) Rampa (calculo analitico): o casco escorrega com atrito e sai da ponta com
   velocidade v = raiz(2 g L (sen(a) - mu cos(a))), inclinado do angulo da rampa.
2) Apos a ponta (integracao numerica RK4, 2 graus de liberdade): queda livre,
   entrada na agua e oscilacao em heave e roll. A cada passo a malha do STL e
   recortada pela linha d'agua para calcular o volume submerso e o centro de
   carena reais; dai saem o empuxo e o momento de restauracao.
3) Massa adicional, amortecimento e arrasto sao estimativas simples.


9. LIMITACOES
-------------
- So heave e roll; nao ha pitch, sway/surge nem ondas.
- A fase na rampa e analitica (sem contato com a ponta da rampa nem rotacao
  de pivotamento; use ROLL_RATE_EXIT para impor uma velocidade inicial de roll).
- O impacto na entrada na agua (slamming) nao e modelado em detalhe.
- Os coeficientes hidrodinamicos nao foram calibrados com ensaios. Use os
  resultados para comparacoes e tendencias (efeito de massa, CG, rampa), nao
  como valor de projeto.


10. PROBLEMAS COMUNS
--------------------
"FileNotFoundError" ao ler o STL
    O caminho ou o nome (maiusculas/minusculas) em STL_FILE esta errado, ou o
    arquivo nao foi enviado ao Colab. Use --stl para indicar o caminho.

"unrecognized arguments: -f ...json"
    Ja tratado na versao atual (o programa ignora argumentos desconhecidos).

Grafico nao aparece no Colab
    Veja o final da secao 2.

"o casco afunda" / "GM <= 0"
    Veja a secao 4.
