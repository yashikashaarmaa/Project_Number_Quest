/*
 * Number Quest - a console number guessing game
 * FOCP-I (C Programming) mini project
 */

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

/* ---------- Function prototypes ---------- */
void clearInputBuffer(void);
void showMenu(void);
void showInstructions(void);
void selectDifficulty(int *max, int *attempts);
int getValidGuess(int min, int max);
int calculateScore(int attemptsLeft, int maxNumber);
int playGame(int max, int attempts);

/* ---------- Main: menu loop and play-again loop ---------- */
int main(void)
{
    int choice;
    int max;
    int attempts;
    int score;
    int bestScore = 0;   /* best score of this session */
    char again;

    srand(time(NULL));   /* seed the random generator once */

    do
    {
        showMenu();
        printf("Enter your choice: ");
        if (scanf("%d", &choice) != 1)
        {
            choice = 0;  /* non-numeric input becomes an invalid choice */
        }
        clearInputBuffer();

        switch (choice)
        {
            case 1:
                do
                {
                    selectDifficulty(&max, &attempts);
                    score = playGame(max, attempts);

                    if (score > bestScore)
                    {
                        bestScore = score;
                        printf("*** New best score! ***\n");
                    }
                    printf("Best score this session: %d\n", bestScore);

                    printf("\nPlay again? (y/n): ");
                    if (scanf(" %c", &again) != 1)
                    {
                        again = 'n';
                    }
                    clearInputBuffer();
                } while (again == 'y' || again == 'Y');
                break;
            case 2:
                showInstructions();
                break;
            case 3:
                printf("\nThanks for playing Number Quest. Goodbye!\n");
                break;
            default:
                printf("\nInvalid choice. Please enter 1, 2 or 3.\n");
        }
    } while (choice != 3);

    return 0;
}

/* Throw away everything left on the current input line */
void clearInputBuffer(void)
{
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF)
    {
        /* do nothing, just read and discard */
    }
}

void showMenu(void)
{
    printf("\n=============================\n");
    printf("        NUMBER QUEST\n");
    printf("=============================\n");
    printf("1. Play\n");
    printf("2. Instructions\n");
    printf("3. Exit\n");
}

void showInstructions(void)
{
    printf("\n--- INSTRUCTIONS ---\n");
    printf("The computer picks a secret number.\n");
    printf("Guess it before you run out of attempts.\n");
    printf("After each guess you are told if it is too high or too low.\n");
    printf("Invalid or out-of-range guesses do not use up an attempt.\n");
    printf("Fewer attempts used and harder levels give a higher score.\n");
}

/* Sets *max and *attempts through pointers (two return values) */
void selectDifficulty(int *max, int *attempts)
{
    int level = 0;

    while (level < 1 || level > 3)
    {
        printf("\nSelect difficulty:\n");
        printf("1. Easy   (1-50,  10 attempts)\n");
        printf("2. Medium (1-100,  7 attempts)\n");
        printf("3. Hard   (1-200,  6 attempts)\n");
        printf("Enter your choice: ");
        if (scanf("%d", &level) != 1)
        {
            level = 0;
        }
        clearInputBuffer();

        switch (level)
        {
            case 1:
                *max = 50;
                *attempts = 10;
                break;
            case 2:
                *max = 100;
                *attempts = 7;
                break;
            case 3:
                *max = 200;
                *attempts = 6;
                break;
            default:
                printf("Invalid choice. Please enter 1, 2 or 3.\n");
        }
    }
}

/* Keeps asking until the player enters a number between min and max */
int getValidGuess(int min, int max)
{
    int guess;

    while (1)
    {
        printf("Enter your guess (%d-%d): ", min, max);
        if (scanf("%d", &guess) != 1)
        {
            printf("That is not a number. Try again.\n");
            clearInputBuffer();
        }
        else
        {
            clearInputBuffer();
            if (guess < min || guess > max)
            {
                printf("Out of range! Enter a number from %d to %d.\n", min, max);
            }
            else
            {
                return guess;
            }
        }
    }
}

/* Bigger range = more points per attempt left */
int calculateScore(int attemptsLeft, int maxNumber)
{
    return (attemptsLeft + 1) * (maxNumber / 5);
}

/* Plays one round. Returns the score (0 if the player loses) */
int playGame(int max, int attempts)
{
    int secret = rand() % max + 1;
    int attemptsLeft = attempts;
    int guess;
    int difference;
    int score;

    printf("\nI am thinking of a number between 1 and %d.\n", max);
    printf("You have %d attempts. Good luck!\n", attempts);

    while (attemptsLeft > 0)
    {
        printf("\nAttempts left: %d\n", attemptsLeft);
        guess = getValidGuess(1, max);
        attemptsLeft--;   /* only valid guesses reach this line */

        if (guess == secret)
        {
            score = calculateScore(attemptsLeft, max);
            printf("\nYOU WIN! The number was %d.\n", secret);
            printf("You used %d attempt(s). Score: %d\n", attempts - attemptsLeft, score);
            return score;
        }

        if (guess > secret)
        {
            printf("Too high!\n");
            difference = guess - secret;
        }
        else
        {
            printf("Too low!\n");
            difference = secret - guess;
        }

        if (difference <= 5)
        {
            printf("You are very close!\n");
        }
    }

    printf("\nYOU LOSE! You ran out of attempts. The number was %d.\n", secret);
    return 0;
}
