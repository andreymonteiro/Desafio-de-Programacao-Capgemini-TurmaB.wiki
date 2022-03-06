## ✏️Resolução

    questões de pacote;

    import java.util.ArrayList;
    import java.util.List;
    importar java.util.Scanner;

    classe pública Perguntao02 {

	public static void main(String[] args) {
		Entrada do Scanner = new Scanner(System.in);

		ArrayList<Integer> n = new ArrayList();
		loop booleano = true;

		while (laço) {
			System.out.println("Digite os numeros do vetor (Para completar uma letra): ");
			if (entrada.hasNextInt()) {
				n.add(entrada.nextInt());
			} outro {
				laço = falso;
			}
		}
		
		vetorLista(n);
	}

	public static int vetorLista(List<Integer> n) {
		int x = 2;
		int pares = 0;

		for (int i = 0; i < n.size(); i++) {
			for (int o = 0; o < n.size(); o++) {
				if (n.get(i) - n.get(o) == x) {
					pares++;
				}
			}
		}
		System.out.print("Saida:" + pares);
		retornar pares;

	}

    }