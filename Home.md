package exercicios;

import java.util.Scanner;

public class ListaTelefonica2 {
	public static void main(String[] args) {
		// 1 - variáveis
		String horarioInicial;
		String horarioFinal = "";
		float vlrChamada;
		float vlrTotalConta = 0;
		float vlrMinuto;
		int duracao;
		int horaIni;
		int minutoIni;
		int horaFim;
		int minutoFim;
		Scanner leia = new Scanner(System.in);

		do {
			do {
				do {
					System.out.print("Digite o horário inicial da chamada (FIM para encerrar): ");
					horarioInicial = leia.next();
					if (horarioInicial.equalsIgnoreCase("FIM")) {
						break;
					}
				} while (!horaEhValida(horarioInicial));

				if (horarioInicial.equalsIgnoreCase("FIM")) {
					break;
				}

				do {
					System.out.print("Digite o horário final da chamada: ");
					horarioFinal = leia.next();
				} while (!horaEhValida(horarioFinal));

				if (horarioInicial.compareTo(horarioFinal) >= 0) {
					System.out.println("Erro, horário final deve ser maior que o inicial");
				}

			} while (horarioInicial.compareTo(horarioFinal) >= 0);

			if (horarioInicial.equalsIgnoreCase("FIM")) {
				break;
			}
			// cálculos

			horaIni = Integer.parseInt(horarioInicial.substring(0, 2));
			minutoIni = Integer.parseInt(horarioInicial.substring(3));
			horaFim = Integer.parseInt(horarioFinal.substring(0, 2));
			minutoFim = Integer.parseInt(horarioFinal.substring(3));
			duracao = (horaFim - horaIni) * 60 + (minutoFim - minutoIni);

			if (horaIni < 6) {
				vlrMinuto = (float) 0.10;
			} else if (horaIni < 8 || horaIni > 18) {
				vlrMinuto = 0.15f;
			} else {
				vlrMinuto = (float) 0.20;
			}

			vlrChamada = vlrMinuto * duracao;
			System.out.println("O valor desta chamada é: " + vlrChamada);
			vlrTotalConta = vlrTotalConta + vlrChamada;

		} while (!horarioInicial.equalsIgnoreCase("FIM"));

		System.out.println("O valor total da conta é: " + vlrTotalConta);
	}

	public static boolean horaEhValida(String horario) {
		int hora, minuto;

		//Verificar se tem 5 posições para atender o formato HH:MM
		if(horario.length()!=5){
			System.out.println("A hora tem que ser no formato HH:MM");
			return false;
		}
		
		try {
			hora = Integer.parseInt(horario.substring(0, 2));
			minuto = Integer.parseInt(horario.substring(3));
		} catch (NumberFormatException e) {
			System.out.println("Horario Inválido, digite no formato HH:MM");
			return false;
		}

		if (horario.charAt(2) != ':') {
			System.out.println("Horario Inválido, digite no formato HH:MM");
			return false;
		}
		if (hora < 0 || hora > 23) {
			System.out.println("Horario Inválido, digite hora entre 0 e 23");
			return false;
		}
		if (minuto < 0 || minuto > 59) {
			System.out.println("Horario Inválido, digite minuto entre 0 e 59");
			return false;
		}

		return true;
	}
}
