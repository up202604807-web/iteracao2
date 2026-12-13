import java.io.File;
import java.io.FileNotFoundException;
import java.util.Formatter;
import java.util.Scanner;
import java.util.Locale;
public class Main {
    static Scanner ler = new Scanner(System.in);
    public static final int MAXESTUDANTES = 100;
    public static final int MAXPROJETOS = 100;
    public static final int MAXPREFS = 5;
    public static final String PATH = "ficheiros/";
    public static final String FESTUDANTES = "estudantes.txt";
    public static final String FPREFERENCIAS = "preferencias.txt";
    public static final String FPROJETOS = "projetos.txt";
    public static final String FATRIBUICOES = "atribuicoes.txt";
    public static final String FPROJATUALIZADOS = "projetos_atualizados.txt";
    public static void main(String[] args) throws FileNotFoundException {
        Locale.setDefault(Locale.US);
        int[] numEst = new int[MAXESTUDANTES];
        int[] ramoEst = new int[MAXESTUDANTES];
        int[] ectsInsc = new int[MAXESTUDANTES];
        int[] ectsConc = new int[MAXESTUDANTES];
        int[] projAtrib = new int[MAXESTUDANTES];
        int[] prefObtida = new int[MAXESTUDANTES];
        String[] nomeEst = new String[MAXESTUDANTES];
        float[] mediaEst = new float[MAXESTUDANTES];
        float[] pontEst = new float[MAXESTUDANTES];
        int[] codProj = new int[MAXPROJETOS];
        String[] nomeProj = new String[MAXPROJETOS];
        int[] ramoProj = new int[MAXPROJETOS];
        int[] vagasDisp = new int[MAXPROJETOS];
        int[] vagasOcup = new int[MAXPROJETOS];
        int[][] prefs = new int[MAXESTUDANTES][5];
        int [] totais=new int[2];
        int opcao;
        boolean carregado = false;
        do {
            menu();
            opcao = ler.nextInt();
            if (opcao == 1) {
                interpretarOpcao(opcao, numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib, prefObtida, codProj, nomeProj, ramoProj, vagasDisp, vagasOcup, prefs, totais);
                carregado = true;
            } else if (opcao >= 2 && opcao <= 10) {
                if (!carregado) {
                    System.out.print("Precisa de carregar os dados nos ficheiros. Seleciona a opção 1 do menu.\n");
                } else {
                    interpretarOpcao(opcao, numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib, prefObtida, codProj, nomeProj, ramoProj, vagasDisp, vagasOcup, prefs, totais);
                }
            } else if (opcao != 0) {
                System.out.print("Opção inválida.\n"); 
            }
        } while (opcao != 0);
    }
    public static void menu() {
        System.out.print("----------ATRIBUIÇÃO DE PROJETOS DE ESTÁGIO ----------\n" +
                "1 - Carregar dados dos ficheiros\n" +
                "2 - Listar estudantes por pontuação\n" +
                "3 - Listar projetos\n" +
                "4 - Listar projetos por procura\n" +
                "5 - Executar atribuiçãode projetos\n" +
                "6 - Consultar estudantes colocados\n" +
                "7 - Consultar estudantes não colocados\n" +
                "8 - Consultar projetos com vagas disponíveis\n" +
                "9 - Apresentar estatísticas\n" +
                "10 - Guardar resultados em ficheiros\n" +
                "0 - Sair\n" +
                "Digite a opção do menu:");
    }
    public static void interpretarOpcao(int opcao, int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] projAtrib, int[] prefObtida, int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup, int[][] prefs, int[] totais) throws FileNotFoundException {
        switch (opcao) {
            case 1:
                totais[0] = carregarDadosEstudantes(numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib);
                totais[1] = carregarDadosProjetos(codProj, nomeProj, ramoProj, vagasDisp, vagasOcup);
                carregarPreferencias(prefs, totais[0], totais[1], ramoEst,numEst, codProj, ramoProj);
                reiniciarAtribuicoes(totais[0], totais[1], projAtrib, prefObtida, vagasOcup);
                break;
            case 2:
                listarEstudantesPA(totais[0], numEst, nomeEst,ramoEst, ectsInsc, ectsConc, mediaEst, pontEst);
                break;
            case 3:
                listarProjetos(totais[1], codProj, nomeProj, ramoProj, vagasDisp, vagasOcup);
                break;
            case 4:
                listarProjetosPorProcura(totais[0], totais[1], prefs, codProj, nomeProj);
                break;
            case 5:
                executarAtribuicao(totais[0], totais[1], prefs, numEst, ectsConc, mediaEst, pontEst, codProj, vagasDisp, vagasOcup, projAtrib, prefObtida);
                break;
            case 6:
                consultarColocados(totais[0], numEst, nomeEst, projAtrib, prefObtida, pontEst);
                break;
            case 7:
                consultarNaoColocados(totais[0], numEst, nomeEst, projAtrib, pontEst);
                break;
            case 8:
                consultarVagasDisponiveis(totais[1], codProj, nomeProj, vagasDisp, vagasOcup);
                break;
            case 9:
                apresentarEstatisticas(totais[0], totais[1], projAtrib, prefObtida, vagasDisp, vagasOcup);
                break;
            case 10:
                guardarResultados(totais[0], totais[1], numEst, projAtrib, prefObtida, pontEst, codProj, nomeProj, ramoProj, vagasDisp, vagasOcup);
                break;
            case 0:
                System.out.print("A sair.\n");
                break;
            default:
                System.out.print("Numero da opção errada.\n");
                break;
        }
    }
    public static String[] dividirLinha(String linha) {
        String[] dados = linha.split(";");
        for (int i = 0; i < dados.length; i++) {
            dados[i] = dados[i].trim();
        }
        return dados;
    }
    public static int carregarDadosEstudantes(int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] projAtrib) throws FileNotFoundException {
        Scanner inE = new Scanner(new File(PATH + FESTUDANTES));
        if (!FESTUDANTES.exists()) {
        System.out.print("Ficheiro " + FESTUDANTES + " não encontrado.\n");
    } else{
        int i= 0;
        while (inE.hasNextLine()&& i<MAXESTUDANTES) {
            String linha = inE.nextLine().trim();
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                String[] dados = dividirLinha(linha);
                if (validarEstudante(linha, dados, numEst, i)) {
                    numEst[i] = Integer.parseInt(dados[0]);
                    nomeEst[i] = dados[1];
                    ramoEst[i] = Integer.parseInt(dados[2]);
                    ectsInsc[i] = Integer.parseInt(dados[3]);
                    ectsConc[i] = Integer.parseInt(dados[4]);
                    mediaEst[i] = Float.parseFloat(dados[5]);
                    pontEst[i] = calculoPA(mediaEst[i], ectsConc[i], ectsInsc[i]);
                    projAtrib[i] = 0;
                    System.out.print("Dados dos estudantes carregado.\n");
                    i++;
                }
            }
            }
        }
        inE.close();
        return i;
    }
    public static float calculoPA(float x, int y, int z) {
        return x * ((float) y / z);
    }
    public static boolean validarEstudante(String linha, String[] dados, int[] numEst, int i) {
        boolean valido = false;
        if (i >= numEst.length) {
            System.out.print("Capacidade máxima de estudantes atingida na linha" + linha + "\n");
        } else if (dados.length != 6) {
            System.out.print("Número de informações inválido na linha " + linha + "\n");
        } else if (!validarInt(dados[0]) || !validarInt(dados[2]) || !validarInt(dados[3]) || !validarInt(dados[4]) ) {
            System.out.print("Valor numérico inválido na linha " + linha + "\n");
        } else if (dados[1].isEmpty()) {
            System.out.print("Nome vazio na linha" + linha + "\n");
        } else if (pesquisarElemento(numEst, i, Integer.parseInt(dados[0]))>=0) {
            System.out.print("Número de estudante repetido na linha " + linha + "\n");
        } else if (Integer.parseInt(dados[2]) < 1) {
            System.out.print("Ramo inválido na linha" + linha + "\n");
        } else if (Integer.parseInt(dados[3]) <= 0) {
            System.out.print("ECTS inscritos deve ser superior a zero na linha " + linha + "\n");
        } else if (Integer.parseInt(dados[4]) > Integer.parseInt(dados[3])) {
            System.out.print("ECTS concluídos superiores aos inscritos na linha" + linha + "\n");
        } else if (Double.parseDouble(dados[5]) < 0 || Double.parseDouble(dados[5]) > 20) {
            System.out.print("Média fora do intervalo 0-20 na linha " + linha + "\n");
        } else {
            valido = true;
        }
        return valido;
    }
     public static boolean validarInt(String dado){
        boolean valido=true;
        int i=0;
        if(dado.isEmpty() || dado.length() > 9){
            valido=false;
        } else {
            while (valido && i < dado.length()) {
                if (dado.charAt(i) < '0' || dado.charAt(i) > '9') {
                    valido = false;
                }
                i++;
            }
        }
        return valido;
     }
    public static int pesquisarElemento(int[] dados, int i, int dado){
        int k = -1;
        int j = 0;
        while (k < 0 && j < i) {
            if (dados[j] == dado) {
                k= j;
            }
            j++;
        }
        return k;
    }
    public static int carregarDadosProjetos(int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup) throws FileNotFoundException {
        int i = 0;
        if(!FPROJETOS.exists()){
         System.out.print("Ficheiro " + FPROJETOS + " não encontrado.\n");
        }else{
        Scanner inProj = new Scanner(new File(PATH + FPROJETOS));
        while (inProj.hasNextLine() && i<MAXPROJETOS) {
                String linha = inProj.nextLine().trim();
                if (!linha.isEmpty() && linha.charAt(0) != '#') {
                    String[] dados = dividirLinha(linha);
                    if (validarProjetos(linha,dados, codProj,i)) {
                        codProj[i] = Integer.parseInt(dados[0]);
                        nomeProj[i] = dados[1];
                        ramoProj[i] = Integer.parseInt(dados[2]);
                        vagasDisp[i] = Integer.parseInt(dados[3]);
                        vagasOcup[i] = 0;
                        System.out.print("Dados dos projetos carregado.\n");
                        i++;
                    } else {
                        System.out.print("Dados dos projetos inválidos.\n");
                    }
                }
            }
        }
        inProj.close();
        return i;
    }
    public static boolean validarProjetos(String linha, String[] dados, int[] codProj, int i) {
        boolean valido = false;
        if (i >= codProj.length) {
            System.out.print("Capacidade máxima de projetos atingida na linha  " + linha + "\n");
        } else if (dados.length != 4) {
            System.out.print("Número de campos inválido na linha " + linha + "\n");
        } else if (!validarInt(dados[0]) || !validarInt(dados[2]) || !validarInt(dados[3])) {
            System.out.print("Valor não inteiro na linha " + linha + "\n");
        } else if (dados[1].isEmpty()) {
            System.out.print("Designação vazia na linha " + linha + "\n");
        } else if (Integer.parseInt(dados[0]) == 0) {
            System.out.print("Código de projetos inválido na linha " + linha + "\n");
        } else if (pesquisarElemento(codProj, i, Integer.parseInt(dados[0])) >= 0) {
            System.out.print("Código de projetos repetido na linha " + linha + "\n");
        } else if (Integer.parseInt(dados[2]) < 1) {
            System.out.print("Ramo inválido na linha " + linha + "\n");
        } else if (Integer.parseInt(dados[3]) <= 0) {
            System.out.print("O número de vagas deve ser superior a zero na linha " + linha + "\n");
        } else {
            valido = true;
        }
        return valido;
    }
    public static void carregarPreferencias(int[][] prefs, int numEstudantes, int numProj, int[] ramoEst, int []numEst, int[] codProj, int[] ramoProj) throws FileNotFoundException {
     for (int i = 0; i < totais[0]; i++) {
        for (int j = 0; j < MAXPREFS; j++) {
            prefs[i][j] = 0;
        }
    }
    File f = new File(PATH + FPREFERENCIAS);
    if (!f.exists()) {
        System.out.print("Ficheiro " + FPREFERENCIAS + " não encontrado.\n");
    } else {
        Scanner inPref = new Scanner(f);
        while (inPref.hasNextLine()) {
            String linha = inPref.nextLine().trim();
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                String[] dados = dividirLinha(linha);
                // a validação já imprime o erro concreto, por isso não há "else"
                if (validarPreferencias(linha, dados, totais, ramoEst, numEst, codProj, ramoProj)) {
                    int i = pesquisarElemento(numEst, totais[0], Integer.parseInt(dados[0]));
                    for (int j = 1; j <= MAXPREFS; j++) {
                        prefs[i][j - 1] = Integer.parseInt(dados[j]);
                    }
                }
            }
        }
        inPref.close();
        System.out.print("Preferências carregadas.\n");
    }
}
    public static boolean validarPreferencias(String linha,String[] dados,int numEstudantes, int[] ramoEst, int[] numEst, int[]codProj, int[]ramoProj, int numProjetos){
        int k=0; boolean valido=true; boolean validadas=true;
        if (dados.length != MAXPREFS + 1) {
            System.out.print("Número de campos inválido na linha " + linha + "\n");
            valido = false;      
            validadas = false;
        }
        else {
            while (valido && k < dados.length) {
                valido = validarInt(dados[k]);
                k++;
            }
        } if(valido) {
            int numero = Integer.parseInt(dados[0]);
            int j = pesquisarElemento(numEst, numEstudantes, numero);
            if (j < 0) {
                System.out.print("Preferências de estudante inexistente de numero" + numero + "\n");
                validadas = false;
            } else {
                validadas=preferenciasValidas(numero, dados, ramoEst[j], codProj, ramoProj, numProjetos);
            }
        }else{
            System.out.print("Valor não inteiro na linha " + linha + "\n");
            validadas = false;
        }
        return validadas;
    }
    public static boolean preferenciasValidas(int numero, String[] dados, int ramoEst, int[] codProj, int[] ramoProj, int numProjetos) {
        boolean valido= true;
        for (int j = 1; j <= MAXPREFS; j++) {
            int pref = Integer.parseInt(dados[j]);
            if (pref != 0) {
                int i= pesquisarElemento(codProj, numProjetos, pref);
                if (i < 0) {
                    System.out.print("Estudante " + numero + " indicou o projeto inexistente " + pref + "\n");
                    valido= false;
                } else if (ramoProj[i] != ramoEst) {
                    System.out.print("Estudante " + numero + " indicou o projeto " + pref + " de outro ramo.\n");
                    valido= false;
                }
                if (preferenciaRepetida(dados, j, pref)) {
                    System.out.print("Estudante " + numero + " repetiu o projeto " + pref + "\n");
                    valido= false;
                }
            }
        }
        return valido;
    }
    public static boolean preferenciaRepetida(String[] dados, int posicao, int pref) {
        boolean repetida = false;
        int k = 1;
        while (!repetida && k < posicao) {
            if (Integer.parseInt(dados[k]) == pref) {
                repetida = true;
            }
            k++;
        }
        return repetida;
    }
    public static void listarEstudantesPA(int numEstudantes, int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst) {
        if (numEstudantes == 0) {
            System.out.println("Não existem estudantes carregados.");
        } else {
            int[] ordem = criarOrdem(numEstudantes);
            ordenarPorSeriacao(ordem, numEst, ectsConc, mediaEst, pontEst);
            System.out.print("Número;Nome;Ramo;Média;Eficácia;Pontuação\n");
            for (int k = 0; k < numEstudantes; k++) {
                int i = ordem[k];
                outprintEstudante(numEst[i], nomeEst[i], ramoEst[i], mediaEst[i], calculoEficacia(ectsConc[i], ectsInsc[i]), pontEst[i]);
            }
        }
    }
    public static float calculoEficacia(int x, int y) {
        return (float) x / y;
    }
    public static int[] criarOrdem(int n) {
        int[] ordem = new int[n];
        for (int i = 0; i < n; i++) {
            ordem[i] = i;
        }
        return ordem;
    }
    public static void trocar(int[] v, int a, int b) {
        int aux = v[a];
        v[a] = v[b];
        v[b] = aux;
    }
    public static boolean compararCandidatos(int a, int b, int[] numEst, int[] ectsConc, float[] mediaEst, float[] pontEst) {
        boolean aFrente;
        if (Math.abs(pontEst[a] - pontEst[b]) > 0.0001f) {
            aFrente = pontEst[a] > pontEst[b];
        } else if (ectsConc[a] != ectsConc[b]) {
            aFrente = ectsConc[a] > ectsConc[b];
        } else if (Math.abs(mediaEst[a] - mediaEst[b]) > 0.0001f) {
            aFrente = mediaEst[a] > mediaEst[b];
        } else {
            aFrente = numEst[a] < numEst[b];
        }
        return aFrente;
    }
    public static void ordenarPorSeriacao(int[] indices, int[] numEst, int[] ectsConc, float[] mediaEst, float[] pontEst) {
        for (int i = 0; i < indices.length - 1; i++) {
            int melhor = i;
            for (int j = i + 1; j < indices.length; j++) {
                if (compararCandidatos(indices[j], indices[melhor], numEst, ectsConc, mediaEst, pontEst)) {
                    melhor = j;
                }
            }
            trocar(indices, i, melhor);
        }
    }
    public static void outprintEstudante(int numero, String nome, int ramo, float media, float eficacia, float pontuacao) {
        System.out.printf("%d %s %d %.2f %.2f%% %.2f %n", numero, nome, ramo, media, eficacia * 100, pontuacao);
    }
     public static void listarProjetos(int numProjetos, int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup) {
        if (numProjetos == 0) {
            System.out.println("Não existem projetos carregados.");
        } else {
            int[] ordem = criarOrdem(numProjetos);
            ordenarProjetosPorCodigo(ordem, codProj);
            System.out.printf("%s %s %s %s %s %s%n", "Código", "Designação", "Ramo", "Vagas", "Ocupadas", "Disponíveis");
            for (int k = 0; k < numProjetos; k++) {
                int i= ordem[k];
                outprintProjeto(codProj[i], nomeProj[i], ramoProj[i], vagasDisp[i], vagasOcup[i]);
            }
        }
    }
    public static void outprintProjeto(int codigo, String designacao, int ramo, int vagas, int ocupadas) {
        System.out.printf("%d %s %d %d %d %d%n", codigo, designacao, ramo, vagas, ocupadas, vagas-ocupadas);
    }
    public static void ordenarProjetosPorCodigo(int[] indices, int[] codProj) {
        for (int i = 0; i < indices.length - 1; i++) {
            int menor = i;
            for (int j = i + 1; j < indices.length; j++) {
                if (codProj[indices[j]] < codProj[indices[menor]]) {
                    menor = j;
                }
            }
            trocar(indices, i, menor);
        }
    }
     public static void ordenarPorNumero(int[] idx, int[] numEst){
        for (int i = 0; i < idx.length - 1; i++){
            for(int j = i + 1; j < idx.length; j++){
                if(numEst[idx[j]] < numEst[idx[i]]){
                    int temp= idx[i];
                    idx[i] = idx[j];
                    idx[j] = temp;
                }
            }
        }
    }
    public static void listarProjetosPorProcura(int numEstudantes, int numProjetos, int[][] prefs, int[] codProj, String[] nomeProj) {
        if (numProjetos == 0) {
            System.out.println("Não existem projetos carregados.");
        } else {
            int[] procura = calcularProcura(numEstudantes, numProjetos, prefs, codProj);
            int[] ordem = criarOrdem(numProjetos);
            ordenarProjetosPorProcura(ordem, codProj, procura);
            System.out.printf("%s %s %s%n", "Código", "Designação", "1.ª preferência");
            for (int k = 0; k < numProjetos; k++) {
                int p = ordem[k];
                System.out.printf("%d %s %d%n", codProj[p], nomeProj[p], procura[p]);
            }
        }
    }
    public static int[] calcularProcura(int numEstudantes, int numProjetos, int[][] prefs, int[] codProj) {
        int[] procura = new int[numProjetos];
        for (int p = 0; p < numProjetos; p++) {
            for (int i = 0; i < numEstudantes; i++) {
                if (prefs[i][0] == codProj[p]) {
                    procura[p]++;
                }
            }
        }
        return procura;
    }
    public static void ordenarProjetosPorProcura(int[] indices, int[] codProj, int[] procura) {
        for (int i = 0; i < indices.length - 1; i++) {
            int melhor = i;
            for (int j = i + 1; j < indices.length; j++) {
                int pj = procura[indices[j]];
                int pm = procura[indices[melhor]];
                if (pj > pm || (pj == pm && codProj[indices[j]] < codProj[indices[melhor]])) {
                    melhor = j;
                }
            }
            trocar(indices, i, melhor);
        }
    }
    public static void executarAtribuicao(int numEstudantes, int numProjetos, int[][] prefs, int[] numEst, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] codProj, int[] vagasDisp, int[] vagasOcup, int[] projAtrib, int[] prefObtida) {
        reiniciarAtribuicoes(numEstudantes, numProjetos, projAtrib, prefObtida, vagasOcup);
        int ronda = 0;
        while (ronda < MAXPREFS && contarColocados(projAtrib, numEstudantes) < numEstudantes) {
            for (int p = 0; p < numProjetos; p++) {
                atribuirVagasProjeto(p, ronda, numEstudantes, prefs, numEst, ectsConc, mediaEst, pontEst, codProj, vagasDisp, vagasOcup, projAtrib, prefObtida);
            }
            ronda++;
        }
    }
    public static void reiniciarAtribuicoes(int numEstudantes, int numProjetos, int[] projAtrib, int[] prefObtida, int[] vagasOcup) {
        for (int i = 0; i < numEstudantes; i++) {
            projAtrib[i] = 0;
            prefObtida[i] = 0;
        }
        for (int p = 0; p < numProjetos; p++) {
            vagasOcup[p] = 0;
        }
    }
    public static int contarColocados(int[] projAtrib, int numEstudantes) {
        int total = 0;
        for (int i = 0; i < numEstudantes; i++) {
            if (projAtrib[i] != 0) {
                total++;
            }
        }
        return total;
    }
    public static boolean ehCandidato(int i, int codigo, int ronda, int[][] prefs, int[] projAtrib) {
        return projAtrib[i] == 0 && prefs[i][ronda] == codigo;
    }
    public static int[] determinarCandidatos(int codigo, int ronda, int[][] prefs, int[] projAtrib, int numEstudantes) {
        int total = 0;
        for (int i = 0; i < numEstudantes; i++) {
            if (ehCandidato(i, codigo, ronda, prefs, projAtrib)) {
                total++;
            }
        }
        int[] candidatos = new int[total];
        int k = 0;
        for (int i = 0; i < numEstudantes; i++) {
            if (ehCandidato(i, codigo, ronda, prefs, projAtrib)) {
                candidatos[k] = i;
                k++;
            }
        }
        return candidatos;
    }
    public static void atribuirVagasProjeto(int p, int ronda, int numEstudantes, int[][] prefs, int[] numEst, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] codProj, int[] vagasDisp, int[] vagasOcup, int[] projAtrib, int[] prefObtida) {
        int livres = vagasDisp[p] - vagasOcup[p];
        if (livres > 0) {
            int[] candidatos = determinarCandidatos(codProj[p], ronda, prefs, projAtrib, numEstudantes);
            ordenarPorSeriacao(candidatos, numEst, ectsConc, mediaEst, pontEst);
            int k = 0;
            while (k < candidatos.length && k < livres) {
                projAtrib[candidatos[k]] = codProj[p];
                prefObtida[candidatos[k]] = ronda + 1;
                vagasOcup[p]++;
                k++;
            }
        }
    }
    public static void consultarColocados(int numEstudantes, int[] numEst, String[] nomeEst, int[] projAtrib, int[] prefObtida, float[] pontEst) {
        int[] idx = criarOrdem(numEstudantes);
        ordenarPorNumero(idx, numEst);
        System.out.println("\nESTUDANTES COLOCADOS");
        System.out.printf("%-10s %-22s %-9s %-12s %s%n", "Número", "Nome", "Projeto", "Preferência", "Pontuação");
        for (int k = 0; k < numEstudantes; k++) {
            int i = idx[k];
            if (projAtrib[i] != 0) {
                System.out.printf("%-10d %-22s %-9d %-12s %.2f%n", numEst[i], nomeEst[i], projAtrib[i], prefObtida[i]+".ª", pontEst[i]);
            }
        }
    }
    public static void consultarNaoColocados(int numEstudantes, int[] numEst, String[] nomeEst, int[] projAtrib, float[] pontEst) {
        int[] idx = criarOrdem(numEstudantes);
        ordenarPorNumero(idx, numEst);
        System.out.println("\nESTUDANTES NÃO COLOCADOS");
        System.out.printf("%-10s %-22s %s%n", "Número", "Nome", "Pontuação");
        for (int k = 0; k < numEstudantes; k++) {
            int i = idx[k];
            if (projAtrib[i] == 0) {
                System.out.printf("%-10d %-22s %.2f%n", numEst[i], nomeEst[i], pontEst[i]);
            }
        }
    }
    public static int[] ordenarProjetos(int numProj, int[] codProj, int[] chave) {
        int[] idx = criarOrdem(numProj);
        for (int i = 0; i < numProj - 1; i++) {
            for (int j = i + 1; j < numProj; j++) {
                boolean maiorChave = chave[idx[j]] > chave[idx[i]];
                boolean empate = chave[idx[j]] == chave[idx[i]] && codProj[idx[j]] < codProj[idx[i]];
                if (maiorChave || empate) {
                    int temp = idx[i];
                    idx[i] = idx[j];
                    idx[j] = temp;
                }
            }
        }
        return idx;
    }
    public static void consultarVagasDisponiveis(int[] totais, int numProj, int[] codProj, String[] nomeProj, int[] vagasDisp, int[] vagasOcup){
        System.out.print("\n PROJETOS COM VAGAS DISPONÍVEIS\n");
        System.out.printf("%-8s %-40s %s%n", "Código", "Designação", "Vagas livres");
        for(int j=0; j < numProj; j++){
            if (vagasOcup[j] < vagasDisp[j]){
                System.out.printf("%-8d %40s %12d%n", codProj[j], nomeProj[j], vagasDisp[j] - vagasOcup[j]);
            }
        }
    }
   public static void apresentarEstatisticas(int numEstudantes, int numProj, int[] projAtrib, int[] prefObtida, int[] vagasDisp, int[] vagasOcup) {
    int[] distribuicao = new int[MAXPREFS];
    int colocados = 0;
    int totalVagas = 0;
    int ocupadas = 0;
    for (int i = 0; i < numEstudantes; i++) {
        if (projAtrib[i] != 0) {
            colocados++;
            distribuicao[prefObtida[i] - 1]++;
        }
    }
    for (int j = 0; j < numProj; j++) {
        totalVagas = totalVagas + vagasDisp[j];
        ocupadas = ocupadas + vagasOcup[j];
    }
    System.out.print("\n---------- ESTATÍSTICAS DAS ATRIBUIÇÕES ----------\n");
    System.out.print("Total de estudantes: " + numEstudantes + "\n");
    System.out.print("Estudantes colocados: " + colocados + "\n");
    System.out.print("Estudantes não colocados: " + (numEstudantes - colocados) + "\n");
    System.out.printf("Taxa de colocação: %.2f %%%n", 100.0 * colocados / Math.max(1, numEstudantes));
    System.out.print("Total de vagas: " + totalVagas + "\n");
    System.out.print("Vagas ocupadas: " + ocupadas + "\n");
    System.out.printf("Taxa de ocupação: %.2f %%%n", 100.0 * ocupadas / Math.max(1, totalVagas));
    System.out.printf("Colocados na 1.ª preferência: %d (%.2f %% dos colocados)%n", distribuicao[0], 100.0 * distribuicao[0] / Math.max(1, colocados));
    System.out.print("\nDistribuição por preferência:\n");
    for (int k = 0; k < MAXPREFS; k++) {
        System.out.print((k + 1) + ".ª preferência: " + distribuicao[k] + "\n");
    }
    System.out.print("\n");
    imprimirGrafico(distribuicao);
}
public static void imprimirGrafico(int[] distribuicao) {
    for (int k = 0; k < distribuicao.length; k++) {
        System.out.print((k + 1) + ".ª preferência | ");
        for (int b = 0; b < distribuicao[k]; b++) {
            System.out.print("#");
        }
        if (distribuicao[k] > 0) {
            System.out.print(" ");
        }
        System.out.print(distribuicao[k] + "\n");
    }
}
    public static void guardarResultados(int [] totais, int numEstudantes, int numProj, int[] numEst, int[] projAtrib, int[] prefObtida, float[] pontEst, int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup) throws FileNotFoundException{
        Formatter saida = new Formatter (new File( PATH + FATRIBUICOES));
        for (int i = 0; i < numEstudantes; i++){
            saida.format(Locale.US, "%d;%d;%d;%.2f%n", numEst[i], projAtrib[i], prefObtida[i], pontEst[i]);
        }
        saida.close();
        saida = new Formatter (new File (PATH + FPROJATUALIZADOS));
        for (int j = 0; j < numProj; j++){
            saida.format("%d;%s;%d;%d;%d%n", codProj[j], nomeProj[j], ramoProj[j], vagasDisp[j] - vagasOcup[j], vagasOcup[j]);
        }
        saida.close();
        System.out.print("\nResultados guardados em " + FATRIBUICOES + " e " + FPROJATUALIZADOS + ".\n");
    }
}
