# Bem-vindo ao Wiki do StudyTimePlanner!

Bem-vindo ao wiki do **StudyTimePlanner**! Este espaço é dedicado a fornecer um roteiro detalhado do projeto, mostrar o status atual e documentar o software de forma colaborativa.

## Visão Geral

O **StudyTimePlanner** é um script Java criado para auxiliar no planejamento de estudos durante um bootcamp ou curso, calculando quantas horas diárias são necessárias para concluir o curso até uma data final especificada.

### Funcionalidades

- **Entrada de Dados:**
  - Solicita ao usuário a data de início do bootcamp (ou curso).
  - Solicita ao usuário a data final desejada para a conclusão do bootcamp.
  - Pergunta ao usuário quantas horas de estudo são necessárias no total.

- **Cálculo Automático:**
  - Calcula o número total de dias entre a data de início e a data final.
  - Calcula quantas horas por dia você precisa estudar para atingir seu objetivo.
  - Considera a distribuição de horas de estudo nos dias de semana (segunda a sexta-feira) e nos fins de semana (sábado e domingo), conforme as horas informadas pelo usuário.

### Como Usar

- **Requisitos:**
  - Java Development Kit (JDK) instalado.
  - Ambiente de desenvolvimento Java configurado.

- **Execução:**
  1. Abra um terminal ou prompt de comando.
  2. Navegue até o diretório onde o arquivo `StudyPlanner.java` está localizado.
  3. Compile o código usando o comando `javac StudyPlanner.java`.
  4. Execute o programa usando o comando `java StudyPlanner`.
  5. Siga as instruções no console para inserir as datas e as horas de estudo necessárias.

### Exemplo

Suponha que você começou um bootcamp em 01/06/2024 e deseja terminá-lo até 30/06/2024, com um total de 60 horas de curso. O programa calculará quantas horas você precisa estudar por dia e como distribuir essas horas ao longo da semana e nos finais de semana.

#### Entrada de Dados

- **Data de início:** 01/06/2024
- **Data final:** 30/06/2024
- **Horas totais de curso:** 60

#### Resultado

- **Horas diárias necessárias:** aproximadamente 2.31 horas por dia.
- **Distribuição durante a semana:** aproximadamente 3.00 horas por dia de segunda a sexta-feira.
- **Estudo no fim de semana:** 4 horas no sábado e 3 horas no domingo.

### Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para enviar pull requests com melhorias ou correções.

### Licença

Este projeto está licenciado sob a MIT License.

---

## Estrutura do Repositório

### [Código Fonte](https://github.com/dlucioyauh/StudyTimePlanner/blob/main/StudyPlanner.java)

```import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;
import java.util.Scanner;

public class StudyPlanner {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Pergunta ao usuário quando começou o bootcamp
        System.out.print("Quando você começou o bootcamp (formato: dd/MM/yyyy): ");
        String startDateStr = scanner.next();

        // Converter a string de data para LocalDate
        LocalDate startDate = LocalDate.parse(startDateStr, DateTimeFormatter.ofPattern("dd/MM/yyyy"));

        // Pergunta ao usuário a data final do curso
        System.out.print("Qual é a data final do curso (formato: dd/MM/yyyy): ");
        String endDateStr = scanner.next();

        // Converter a string de data final para LocalDate
        LocalDate endDate = LocalDate.parse(endDateStr, DateTimeFormatter.ofPattern("dd/MM/yyyy"));

        // Pergunta ao usuário quantas horas de curso são no total
        System.out.print("Quantas horas de curso são no total: ");
        int totalHours = scanner.nextInt();

        // Pergunta ao usuário quantas horas pode estudar no sábado e no domingo
        System.out.print("Quantas horas você pode estudar no sábado: ");
        int hoursSaturday = scanner.nextInt();
        System.out.print("Quantas horas você pode estudar no domingo: ");
        int hoursSunday = scanner.nextInt();

        // Calcular o número total de dias entre a data de início e a data final
        long totalDays = ChronoUnit.DAYS.between(startDate, endDate) + 1;

        // Calcular quantas horas por dia você precisa estudar
        double hoursPerDay = (double) totalHours / totalDays;

        // Calcular quantas horas de estudo são nos dias de semana (segunda a sexta-feira)
        long weekdaysCount = 0;
        long weekendDaysCount = 0;
        LocalDate date = startDate;
        while (!date.isAfter(endDate)) {
            if (date.getDayOfWeek() == DayOfWeek.SATURDAY || date.getDayOfWeek() == DayOfWeek.SUNDAY) {
                weekendDaysCount++;
            } else {
                weekdaysCount++;
            }
            date = date.plusDays(1);
        }

        // Calcular as horas restantes após considerar os finais de semana
        int totalWeekendHours = (hoursSaturday + hoursSunday) * (int) (weekendDaysCount / 2);
        int remainingHours = totalHours - totalWeekendHours;

        // Calcular quantas horas por dia você precisa estudar nos dias de semana
        double hoursPerWeekday = (double) remainingHours / weekdaysCount;

        // Exibir o resultado formatado
        System.out.println("\nVocê precisa estudar aproximadamente " + String.format("%.2f", hoursPerDay) +
                " horas por dia para terminar o bootcamp até " + endDate);
        System.out.println("Isso equivale a aproximadamente " + String.format("%.2f", hoursPerWeekday) +
                " horas por dia durante os dias de semana.");
        System.out.println("Você pode estudar " + hoursSaturday + " horas no sábado e " + hoursSunday +
                " horas no domingo.");

        // Fechar o scanner.
        scanner.close();
    }
}
```

## Próximos Passos

### Criar uma Página na Web

O próximo passo do projeto é criar uma página na Web responsiva. O objetivo é permitir que os usuários utilizem o código diretamente no navegador, sem a necessidade de baixar uma IDE para testar. A página deverá ser intuitiva e fácil de usar, oferecendo a mesma funcionalidade do código original.

#### Objetivos:
- Desenvolver uma interface de usuário (UI) amigável e responsiva.
- Integrar o código Java existente à página web.
- Facilitar a entrada de dados pelo usuário.
- Exibir os resultados de forma clara.

#### Tecnologias sugeridas:
- HTML5
- CSS3
- JavaScript
- Frameworks front-end (como React, Vue.js ou Angular)
