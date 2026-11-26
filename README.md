# C-Quiz-App
A simple Quiz App developed using C programming. It displays multiple-choice questions one by one, accepts user answers, calculates the final score, and displays the percentage and performance message. This project uses basic C concepts such as variables, loops, conditional statements, and user input.

#include <stdio.h>

void main()
{
    int answer, score = 0, i;

    for(i = 1; i <= 5; i++)
    {
        if(i == 1)
        {
            printf("\n1. Which language is used in this program?\n");
            printf("1. Java\n2. C\n3. Python\n");
            printf("Enter answer: ");
            scanf("%d", &answer);

            if(answer == 2)
                score++;
        }

        else if(i == 2)
        {
            printf("\n2. Which symbol ends a C statement?\n");
            printf("1. ;\n2. :\n3. ,\n");
            printf("Enter answer: ");
            scanf("%d", &answer);

            if(answer == 1)
                score++;
        }

        else if(i == 3)
        {
            printf("\n3. Which function displays output in C?\n");
            printf("1. scanf()\n2. printf()\n3. main()\n");
            printf("Enter answer: ");
            scanf("%d", &answer);

            if(answer == 2)
                score++;
        }

        else if(i == 4)
        {
            printf("\n4. Which data type stores whole numbers?\n");
            printf("1. int\n2. float\n3. char\n");
            printf("Enter answer: ");
            scanf("%d", &answer);

            if(answer == 1)
                score++;
        }

        else if(i == 5)
        {
            printf("\n5. Which loop runs while a condition is true?\n");
            printf("1. if\n2. while\n3. switch\n");
            printf("Enter answer: ");
            scanf("%d", &answer);

            if(answer == 2)
                score++;
        }
    }

    printf("\n===== QUIZ COMPLETED =====\n");
    printf("Your score: %d/5\n", score);
    printf("Percentage: %d%%\n", score * 100 / 5);

    if(score >= 4)
        printf("Excellent!\n");
    else if(score >= 3)
        printf("Good job!\n");
    else
        printf("Keep practicing!\n");
}