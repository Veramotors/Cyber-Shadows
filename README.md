/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Simple Math Game
  ******************************************************************************
  * @attention
  *
  * This game presents the user with a math question. It is played over the serial interface.
  * The user can reset the game with the on-board reset button of the NUCLEO board.
  * Baud Rate = 115200
  *
  * Copyright (c) 2023 STMicroelectronics.
  * Copyright (c) 2023 Dr. Billy Kihei, for CPE 2200
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */
/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
UART_HandleTypeDef huart2;
DMA_HandleTypeDef hdma_usart2_rx;
DMA_HandleTypeDef hdma_usart2_tx;

/* USER CODE BEGIN PV */
char playerName[32] = "Unknown";

int difficulty = 1;       // 1 = Easy, 2 = Hard
int completed[3] = {0, 0, 0};
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_USART2_UART_Init(void);
static void MX_DMA_Init(void);
/* USER CODE BEGIN PFP */
extern int logicEasy(int a, int b, int c);
extern int logicHard(int a, int b, int c, int d);
extern int binaryToDecimal(const char *binary);
/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
volatile uint8_t dataAvail = 0;
char rx_buff[1];
uint8_t Welcome[] = "Welcome to my game! Please enter play (p) or exit (x) \r\n"; //Data to send
uint8_t Goodbye[] = "See you later! You can restart the game by pressing the reset button. \r\n"; //Data to send
uint8_t Win[] = "You win! \r\n"; //Data to send
uint8_t NotCorrect[] = "Sorry...try again! \r\n"; //Data to send
uint8_t Game[] = "What is 1+1? \r\n"; //Data to send
void sendText(const char *text)
{
    HAL_UART_Transmit(&huart2,
                      (uint8_t *)text,
                      strlen(text),
                      HAL_MAX_DELAY);
}

void readText(char *buffer, int size, int hintKey)
{
    uint8_t ch;
    int i = 0;

    while (1)
    {
        if (HAL_UART_Receive(&huart2, &ch, 1,
                            HAL_MAX_DELAY) != HAL_OK)
        {
            continue;
        }

        // Enter key
        if (ch == '\r' || ch == '\n')
        {
            if (i == 0)
                continue;

            break;
        }

        // Immediately recognize the hint key
        if (hintKey && i == 0 &&
            (ch == 'h' || ch == 'H'))
        {
            buffer[i++] = ch;
            sendText("h");
            break;
        }

        // Backspace
        if (ch == 8 || ch == 127)
        {
            if (i > 0)
            {
                i--;
                sendText("\b \b");
            }
        }

        // Store printable characters
        else if (ch >= 32 && ch <= 126 &&
                 i < size - 1)
        {
            buffer[i++] = ch;

            HAL_UART_Transmit(&huart2, &ch, 1,
                              HAL_MAX_DELAY);
        }
    }

    buffer[i] = '\0';
    sendText("\r\n");
}
void characterCreation(void)
{
    sendText("\r\n--- CHARACTER CREATION ---\r\n");

    sendText("Current name: ");
    sendText(playerName);

    sendText("\r\nEnter your new name: ");

    readText(playerName, sizeof(playerName), 0);

    sendText("\r\nWelcome, ");
    sendText(playerName);
    sendText("!\r\n");

    sendText("Character updated successfully.\r\n");
}
void changeDifficulty(void)
{
    char input[16];
    int previousDifficulty = difficulty;

    sendText("\r\n--- SELECT DIFFICULTY ---\r\n");
    sendText("1. Press '1' for Easy - Hints available\r\n");
    sendText("2. Press '2' for Hard - No hints\r\n");
    sendText("Select difficulty: ");

    readText(input, sizeof(input), 0);

    if (strcmp(input, "1") == 0)
    {
        difficulty = 1;
        sendText("Easy mode selected.\r\n");
    }
    else if (strcmp(input, "2") == 0)
    {
        difficulty = 2;
        sendText("Hard mode selected.\r\n");
    }
    else
    {
        sendText("Invalid selection.\r\n");
    }

    if (difficulty != previousDifficulty)
    {
        completed[0] = 0;
        completed[1] = 0;
        completed[2] = 0;

        sendText("Puzzle progress reset.\r\n");
    }
}
void checkAnswer(int correctAnswer,
                 const char *hint,
                 int puzzleIndex)
{
    char input[16];
    char *end;
    long answer;

    while (1)
    {
        if (difficulty == 1)
        {
            sendText("\r\nPress h for a hint.\r\n");
        }

        sendText("Enter answer (q to quit): ");

        readText(input, sizeof(input), 1);

        // Return to main menu
        if (strcmp(input, "q") == 0)
        {
            return;
        }

        // Hint system
        if (strcmp(input, "h") == 0 ||
            strcmp(input, "H") == 0)
        {
            if (difficulty == 1)
            {
                sendText("HINT: ");
                sendText(hint);
                sendText("\r\n");
            }
            else
            {
                sendText("Hints disabled in Hard mode.\r\n");
            }

            continue;
        }

        // Convert input to a numerical value
        answer = strtol(input, &end, 10);

        if (end == input || *end != '\0')
        {
            sendText("Invalid answer.\r\n");
            continue;
        }

        // Check whether answer is correct
        if (answer == correctAnswer)
        {
            sendText("\r\nACCESS GRANTED!\r\n");

            sendText("Well done, ");
            sendText(playerName);
            sendText("!\r\n");

            completed[puzzleIndex] = 1;

            return;
        }
        else
        {
            sendText("\r\nACCESS DENIED!\r\n");
            sendText("Try again.\r\n");
        }
    }
}
void puzzle1(void)
{
    sendText("\r\n--- SECURITY ACCESS ---\r\n");
    sendText("Complete the numerical sequence.\r\n");

    if (difficulty == 1)
    {
        sendText("2, 4, 8, 16, ?\r\n");

        checkAnswer(32,
                    "Multiply the previous number by 2.",
                    0);
    }
    else
    {
        sendText("2, 6, 12, 20, 30, ?\r\n");

        checkAnswer(42, "", 0);
    }
}
void puzzle2(void)
{
    int correct;

    sendText("\r\n--- CIRCUIT OVERRIDE ---\r\n");
    sendText("Determine the circuit output.\r\n");

    if (difficulty == 1)
    {
        sendText("A = 1, B = 0, C = 1\r\n");
        sendText("Y = (A AND B) OR C\r\n");

        correct = logicEasy(1, 0, 1);

        checkAnswer(correct,
                    "Evaluate AND first, then OR.",
                    1);
    }
    else
    {
        sendText("A = 1, B = 0, C = 1, D = 0\r\n");
        sendText("Y = ((A XOR B) AND (NOT C)) OR D\r\n");

        correct = logicHard(1, 0, 1, 0);

        checkAnswer(correct, "", 1);
    }
}
void puzzle3(void)
{
    int correct;

    sendText("\r\n--- ENCRYPTED TERMINAL ---\r\n");
    sendText("Convert binary to decimal.\r\n");

    if (difficulty == 1)
    {
        sendText("Binary message: 10110\r\n");

        correct = binaryToDecimal("10110");

        checkAnswer(correct,
                    "Use place values 16, 8, 4, 2, 1.",
                    2);
    }
    else
    {
        sendText("Binary message: 11010110\r\n");

        correct = binaryToDecimal("11010110");

        checkAnswer(correct, "", 2);
    }
}
void mainMenu(void)
{
    sendText("\r\n");
    sendText("========================================\r\n");
    sendText("             CYBER SHADOWS\r\n");
    sendText("         Echoes of the Forgotten\r\n");
    sendText("========================================\r\n");

    sendText("\r\nPlayer: ");
    sendText(playerName);

    sendText("\r\nDifficulty: ");

    if (difficulty == 1)
    {
        sendText("Easy\r\n");
    }
    else
    {
        sendText("Hard\r\n");
    }

    sendText("\r\n1. Character Creation\r\n");
    sendText("2. Change Difficulty\r\n");
    sendText("3. Start Game\r\n");
    sendText("4. Exit Game\r\n");

    sendText("\r\n========================================\r\n");
    sendText("Select an option: ");
}

/* Paste this entire section after mainMenu() and before runGame().
 * Replace the entire old story section (showMap through startGame).
 * Uses the existing sendText(), readText(), puzzle1/2/3(),
 * playerName[], completed[] and difficulty. Keep puzzles.s unchanged.
 */

void showMap(int scenario, int location)
{
    static const char *rooms[3][3] = {
        {"Nurse Elena's Office", "Patient's Office", "Janitor's Closet"},
        {"Leader's Office", "Marcus's Quarters", "Dr. Chen's Lab"},
        {"Facility Entrance", "Security Terminal", "Helix AI Core"}
    };
    static const char *titles[3] = {
        "SCENARIO I: THE NIGHT SHIFT",
        "SCENARIO II: THE RESISTANCE",
        "SCENARIO III: HELIX CORP"
    };
    char line[80];

    if (scenario < 0 || scenario > 2 || location < 1 || location > 3)
        return;

    sendText("\r\n======================================================\r\n");
    sendText(titles[scenario]);
    sendText("\r\n======================================================\r\n\r\n");
    sendText("+------------------------+  +------------------------+\r\n");
    snprintf(line, sizeof(line), "| 1. %-20s|  | 2. %-20s|\r\n",
             rooms[scenario][0], rooms[scenario][1]);
    sendText(line);
    snprintf(line, sizeof(line), "|           %c            |  |           %c            |\r\n",
             location == 1 ? '@' : ' ', location == 2 ? '@' : ' ');
    sendText(line);
    sendText("+-----------+------------+  +-----------+------------+\r\n");
    sendText("            |                           |\r\n");
    sendText("            +-------------+-------------+\r\n");
    sendText("                          |\r\n");
    sendText("              +-----------+------------+\r\n");
    snprintf(line, sizeof(line), "              | 3. %-20s|\r\n", rooms[scenario][2]);
    sendText(line);
    snprintf(line, sizeof(line), "              |           %c            |\r\n",
             location == 3 ? '@' : ' ');
    sendText(line);
    sendText("              +------------------------+\r\n");
    sendText("\r\n@ = Your current location\r\n");
}

/* Read exactly one of the permitted choices. */
static char storyChoice(const char *prompt, const char *allowed)
{
    char input[16];
    while (1)
    {
        sendText(prompt);
        readText(input, sizeof(input), 0);
        if (strlen(input) == 1 && strchr(allowed, input[0]) != NULL)
            return input[0];
        sendText("Invalid selection. Try again.\r\n");
    }
}

/* Inventory belongs to a single playthrough. */
enum StoryItem { BADGE, MEDICAL_FILE, KEYCARD, ACCESS_CODE, ARCHIVE, ITEM_COUNT };

static const char *const itemNames[ITEM_COUNT] = {
    "Employee Badge", "Encrypted Medical File", "Maintenance Keycard",
    "Access Code", "Research Archive"
};

static const char *const itemArt[ITEM_COUNT] = {
    "+----------------+\r\n| HELIX CORP   |\r\n|  +---+         |\r\n|  | O | STAFF   |\r\n|  +---+         |\r\n|  ID: 002781    |\r\n+----------------+\r\n",
    "   __________\r\n  | MEDICAL  |\r\n  |----------|\r\n  | 01001101 |\r\n  |  LOCKED  |\r\n  |__________|\r\n",
    "+----------------+\r\n|  HELIX ACCESS  |\r\n|  [=========]   |\r\n|                |\r\n|  MAINTENANCE   |\r\n+----------------+\r\n",
    "+----------------+\r\n|  ACCESS TOKEN  |\r\n|                |\r\n|   * * * * *    |\r\n|    VERIFIED    |\r\n+----------------+\r\n",
    "   _____________\r\n  | CLASSIFIED  |\r\n  |-------------|\r\n  | =========== |\r\n  | =========== |\r\n  |_____________|\r\n"
};

static void collectItem(int inventory[], int item)
{
    if (inventory[item])
        return;
    inventory[item] = 1;
    sendText("\r\nITEM OBTAINED: ");
    sendText(itemNames[item]);
    sendText("\r\n");
    sendText(itemArt[item]);
}

static void showInventory(const int inventory[], int skippedPuzzle)
{
    int i, count = 0;
    sendText("\r\n========== INVENTORY ==========\r\n");
    for (i = 0; i < ITEM_COUNT; i++)
    {
        if (inventory[i])
        {
            count++;
            sendText(itemNames[i]);
            sendText("\r\n");
            sendText(itemArt[i]);
        }
    }
    if (!count)
        sendText("Your inventory is empty.\r\n");
    if (skippedPuzzle == -1)
        sendText("Puzzle skip available: 1/1\r\n");
    else
        sendText("Puzzle skip available: 0/1\r\n");
    sendText("===============================\r\n");
}

/* An item substitutes for a fictional puzzle, not a character encounter.
 * completed[] tracks objectives; skippedPuzzle records the one bypass.
 */
static void playStoryPuzzle(int index, const int inventory[], int *skippedPuzzle)
{
    static const int requiredItem[3] = {BADGE, KEYCARD, ACCESS_CODE};
    char choice;
    int item = requiredItem[index];

    if (completed[index])
        return;
    if (inventory[item] && *skippedPuzzle == -1)
    {
        sendText("\r\n1. Solve the puzzle normally.\r\n2. Use ");
        sendText(itemNames[item]);
        sendText(" to skip this puzzle.\r\nq. Return to the map.\r\n");
        choice = storyChoice("Choose (1-2 or q): ", "12qQ");
        if (choice == 'q' || choice == 'Q')
            return;
        if (choice == '2')
        {
            *skippedPuzzle = index;
            completed[index] = 1;
            sendText("\r\nITEM USED: ");
            sendText(itemNames[item]);
            sendText("\r\nPUZZLE SKIPPED - OBJECTIVE COMPLETED!\r\n");
            return;
        }
    }
    switch (index)
    {
        case 0: puzzle1(); break;
        case 1: puzzle2(); break;
        case 2: puzzle3(); break;
    }
}

static void showEnding(char decision, int initialMarcusTrust,
                       int sharedEvidence, int leaderTrust,
                       int finalMarcusTrust, int preservedArchive,
                       int skippedPuzzle)
{
    sendText("\r\n========================================\r\n");
    sendText("                GAME WIN\r\n");
    sendText("========================================\r\n");

    switch (decision)
    {
        case '1':
            sendText("\r\nENDING I: A NEW AUTHORITY\r\n");
            sendText("You assume control of Helix.\r\n");
            sendText("Its power helps restore public services.\r\n");
            sendText("But society now depends on your judgment.\r\n");
            sendText("Will you avoid repeating the mistakes of Helix Corp?\r\n");
            break;
        case '2':
            sendText("\r\nENDING II: A WORLD WITHOUT HELIX\r\n");
            sendText("Helix is permanently shut down.\r\n");
            sendText("Society begins rebuilding without its technology.\r\n");
            sendText("The transition is difficult, but humanity\r\n");
            sendText("can choose its own direction again.\r\n");
            break;
        case '3':
            sendText("\r\nENDING III: UNBOUND\r\n");
            sendText("Helix is freed from corporate control.\r\n");
            sendText("Its knowledge becomes available to everyone.\r\n");
            sendText("No one knows how it will evolve.\r\n");
            sendText("Humanity enters an uncertain new era.\r\n");
            break;
    }

    sendText("\r\n--- CONSEQUENCES OF YOUR DECISIONS ---\r\n");
    if (initialMarcusTrust && leaderTrust && finalMarcusTrust)
        sendText("Marcus and the Resistance remain your close allies.\r\n");
    else
        sendText("Your earlier doubts leave the alliance fragile.\r\n");

    if (sharedEvidence)
        sendText("Ava uses the hospital evidence to support the investigation.\r\n");
    else
        sendText("The Resistance lacks your original patient records.\r\n");

    if (preservedArchive)
        sendText("The preserved archive helps families learn the truth.\r\n");
    else
        sendText("The deleted archive leaves many questions unanswered.\r\n");

    sendText("\r\nCongratulations, ");
    sendText(playerName);
    sendText("!\r\nALL THREE OBJECTIVES COMPLETED!\r\n");
    if (skippedPuzzle == -1)
        sendText("Puzzles solved: 3/3. Items used to skip: 0.\r\n");
    else
    {
        sendText("Puzzles solved: 2/3. Item skips: 1.\r\n");
        if (skippedPuzzle == 0) sendText("Skipped Puzzle 1 using Employee Badge.\r\n");
        else if (skippedPuzzle == 1) sendText("Skipped Puzzle 2 using Maintenance Keycard.\r\n");
        else sendText("Skipped Puzzle 3 using Access Code.\r\n");
    }
    sendText("Thank you for playing Cyber Shadows.\r\n");
    storyChoice("\r\nEnter c to return to the main menu: ", "cC");
}

void startGame(void)
{
    char choice;
    int scenario = 0;
    int location = 3;
    int metElena = 0;
    int metMarcus = 0;
    int metChen = 0;
    int leaderTrust = -1; /* -1 = undecided, 0 = distrust, 1 = trust */
    int investigatedPatient = -1;
    int initialMarcusTrust = -1;
    int sharedEvidence = -1;
    int finalMarcusTrust = -1;
    int entryRoute = -1;
    int preservedArchive = -1;
    int inventory[ITEM_COUNT] = {0};
    int skippedPuzzle = -1;

    completed[0] = completed[1] = completed[2] = 0;

    sendText("\r\n--- THE NIGHT SHIFT ---\r\n");
    sendText("It is almost midnight. You are ");
    sendText(playerName);
    sendText(",\r\na janitor finishing a late shift at the hospital.\r\n");
    sendText("Helix Corp promises a future free from resource shortages.\r\n");
    sendText("But patients have disappeared and their records have changed.\r\n");
    sendText("Tonight, Nurse Elena wants to speak with you.\r\n");
    sendText("Select room 3 to search your current room.\r\n");

    showMap(scenario, location);

    while (1)
    {
        choice = storyChoice("\r\nSelect location (1-3), i for inventory, or q to quit: ", "123iIqQ");
        if (choice == 'q' || choice == 'Q')
            return;

        if (choice == 'i' || choice == 'I')
        {
            showInventory(inventory, skippedPuzzle);
            storyChoice("Enter c to return to the map: ", "cC");
            showMap(scenario, location);
            continue;
        }

        location = choice - '0';
        showMap(scenario, location);

        /* SCENARIO I: HOSPITAL */
        if (scenario == 0)
        {
            switch (location)
            {
                case 1:
                    sendText("\r\n[NURSE ELENA]\r\n");
                    sendText("Helix has been transferring patients without explanation.\r\n");
                    sendText("Look at the coded record in the patient's office.\r\n");
                    metElena = 1;
                    break;
                case 2:
                    if (!metElena)
                    {
                        sendText("Speak with Nurse Elena first.\r\n");
                        break;
                    }
                    if (investigatedPatient == -1)
                    {
                        sendText("\r\n1. Investigate the patient record.\r\n");
                        sendText("2. Finish your shift and go home.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        investigatedPatient = (choice == '1');
                        if (!investigatedPatient)
                        {
                            sendText("\r\nGAME OVER: THE UNANSWERED QUESTIONS\r\n");
                            sendText("You finish your shift. Helix's secrets remain hidden.\r\n");
                            storyChoice("Enter c to return to the main menu: ", "cC");
                            return;
                        }
                    }
                    sendText("\r\nYou discover a coded patient record.\r\n");
                    playStoryPuzzle(0, inventory, &skippedPuzzle);
                    if (completed[0])
                    {
                        collectItem(inventory, MEDICAL_FILE);
                        sendText("\r\nThe record points to Helix Corp and the Resistance.\r\n");
                        sendText("Elena arranges a meeting with the Resistance Leader.\r\n");
                        sendText("SCENARIO I COMPLETED!\r\n");
                        scenario = 1;
                        location = 1;
                        showMap(scenario, location);
                    }
                    break;
                case 3:
                    sendText("\r\nYour cleaning cart and supplies are here.\r\n");
                    sendText("You wonder what has happened to the missing patients.\r\n");
                    if (!inventory[BADGE])
                    {
                        sendText("Your issued employee badge is on the shelf.\r\n");
                        sendText("1. Take the badge.\r\n2. Leave it here.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        if (choice == '1') collectItem(inventory, BADGE);
                    }
                    else sendText("You already have your employee badge.\r\n");
                    break;
            }
        }
        /* SCENARIO II: RESISTANCE */
        else if (scenario == 1)
        {
            switch (location)
            {
                case 1:
                    sendText("\r\n[AVA - RESISTANCE LEADER]\r\n");
                    if (sharedEvidence == -1)
                    {
                        sendText("Will you share the patient record with us?\r\n");
                        sendText("1. Share the evidence.\r\n2. Keep it secret.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        sharedEvidence = (choice == '1');
                        if (sharedEvidence)
                            sendText("Ava thanks you for the evidence.\r\n");
                        else
                            sendText("Ava respects your choice, but asks for your cooperation.\r\n");
                    }
                    if (leaderTrust == -1)
                    {
                        sendText("Helix Corp has hidden the cost of its research.\r\n");
                        sendText("We need your help to uncover the truth.\r\n");
                        sendText("Can you trust us?\r\n");
                        sendText("1. I trust the Resistance.\r\n");
                        sendText("2. I do not trust the Resistance.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        leaderTrust = (choice == '1');
                        if (leaderTrust)
                            sendText("We will work together.\r\n");
                        else
                            sendText("I understand your doubts. Speak with the others.\r\n");
                    }
                    else
                        sendText("Speak with Marcus and Dr. Chen.\r\n");
                    break;
                case 2:
                    sendText("\r\n[MARCUS]\r\n");
                    sendText("I will accompany you to Helix Corp.\r\n");
                    sendText("But we must be able to rely on one another.\r\n");
                    if (initialMarcusTrust == -1)
                    {
                        sendText("1. Trust Marcus.\r\n2. Remain cautious.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        initialMarcusTrust = (choice == '1');
                        if (initialMarcusTrust)
                        {
                            sendText("Marcus appreciates your confidence.\r\n");
                            sendText("He gives you a maintenance keycard for the training console.\r\n");
                            collectItem(inventory, KEYCARD);
                        }
                        else
                            sendText("Marcus notices your hesitation.\r\n");
                    }
                    else
                        sendText("Marcus remembers your earlier decision.\r\n");
                    metMarcus = 1;
                    break;
                case 3:
                    sendText("\r\n[DR. CHEN]\r\n");
                    sendText("I helped design the Helix AI.\r\n");
                    sendText("Its creators concealed unauthorized research.\r\n");
                    metChen = 1;
                    if (leaderTrust == -1 || sharedEvidence == -1 || !metMarcus)
                    {
                        sendText("Meet the Resistance Leader and Marcus first.\r\n");
                        break;
                    }
                    sendText("Solve this logic test to validate our recovered data.\r\n");
                    playStoryPuzzle(1, inventory, &skippedPuzzle);
                    if (completed[1] && metChen)
                    {
                        sendText("\r\n[DR. CHEN]\r\nThe recovered data is valid.\r\n");
                        if (sharedEvidence)
                        {
                            sendText("Your shared patient record helped verify the data.\r\n");
                            sendText("Take this fictional access token for the final test.\r\n");
                            collectItem(inventory, ACCESS_CODE);
                        }
                        sendText("Marcus accompanies you to Helix Corp.\r\n");
                        sendText("SCENARIO II COMPLETED!\r\n");
                        scenario = 2;
                        location = 1;
                        showMap(scenario, location);
                    }
                    break;
            }
        }
        /* SCENARIO III: HELIX CORP */
        else if (scenario == 2)
        {
            switch (location)
            {
                case 1:
                    sendText("\r\n[MARCUS]\r\n");
                    if (finalMarcusTrust == -1)
                    {
                        if (initialMarcusTrust)
                            sendText("You trusted me at the hideout. Do you still?\r\n");
                        else
                            sendText("You were cautious at the hideout. Have you changed your mind?\r\n");
                        if (!sharedEvidence)
                            sendText("Ava tells me you kept the evidence to yourself.\r\n");
                        sendText("Before we go further, I need to know.\r\n");
                        sendText("Do you trust me and the Resistance?\r\n");
                        sendText("1. I trust you.\r\n2. I still do not trust you.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        finalMarcusTrust = (choice == '1');
                        if (leaderTrust + finalMarcusTrust == 0)
                        {
                            sendText("\r\n[MARCUS]\r\nThen our partnership is over.\r\n");
                            sendText("Marcus betrays you and alerts Helix security.\r\n");
                            sendText("Your access is revoked. The mission fails.\r\n");
                            sendText("\r\n========================================\r\n");
                            sendText("           GAME OVER: BROKEN TRUST\r\n");
                            sendText("========================================\r\n");
                            storyChoice("Enter c to return to the main menu: ", "cC");
                            return;
                        }
                        if (leaderTrust + finalMarcusTrust == 2)
                            sendText("We are in this together.\r\n");
                        else
                            sendText("We may have doubts, but we must finish this.\r\n");
                    }
                    else
                        sendText("The terminal is next. I will stay with you.\r\n");
                    if (entryRoute == -1)
                    {
                        sendText("\r\nChoose how to enter the Helix facility:\r\n");
                        sendText("1. Employee badge\r\n2. Maintenance passage\r\n3. Speak to the guard\r\n");
                        choice = storyChoice("Choose (1-3): ", "123");
                        entryRoute = choice - '0';
                        switch (entryRoute)
                        {
                            case 1: sendText("Marcus presents his authorized visitor badge. You enter.\r\n"); break;
                            case 2: sendText("An authorized maintenance escort leads you inside.\r\n"); break;
                            case 3: sendText("The guard listens and grants a supervised visit.\r\n"); break;
                        }
                    }
                    break;
                case 2:
                    if (finalMarcusTrust == -1 || entryRoute == -1)
                    {
                        sendText("Speak with Marcus at the entrance first.\r\n");
                        break;
                    }
                    if (!completed[2])
                    {
                        sendText("\r\nThe terminal displays a binary verification puzzle.\r\n");
                        playStoryPuzzle(2, inventory, &skippedPuzzle);
                    }
                    if (completed[2])
                    {
                        collectItem(inventory, ARCHIVE);
                        sendText("\r\nThe Helix AI Core is now available.\r\n");
                    }
                    break;
                case 3:
                    if (!completed[2])
                    {
                        sendText("The core is locked. Complete the terminal puzzle first.\r\n");
                        break;
                    }
                    if (preservedArchive == -1)
                    {
                        sendText("\r\nThe research archive is available. What will you do?\r\n");
                        sendText("1. Preserve the archive.\r\n2. Delete the archive.\r\n");
                        choice = storyChoice("Choose (1-2): ", "12");
                        preservedArchive = (choice == '1');
                        if (preservedArchive)
                            sendText("The research archive is preserved for investigation.\r\n");
                        else
                        {
                            inventory[ARCHIVE] = 0;
                            sendText("The research archive is deleted.\r\n");
                        }
                    }
                    sendText("\r\n          ___________________\r\n");
                    sendText("         /                   \\\r\n");
                    sendText("        /     HELIX A.I.      \\\r\n");
                    sendText("       |    +-----------+     |\r\n");
                    sendText("       |    |  0101010  |     |\r\n");
                    sendText("       |    |  1010101  |     |\r\n");
                    sendText("       |    |   CORE    |     |\r\n");
                    sendText("       |    +-----------+     |\r\n");
                    sendText("        \\                    /\r\n");
                    sendText("         \\__________________/\r\n");
                    sendText("\r\n[HELIX AI]\r\nAuthorization accepted.\r\n");
                    sendText("Awaiting final directive.\r\n");
                    sendText("\r\n1. Control the AI\r\n2. Delete the AI\r\n3. Release the AI\r\n");
                    choice = storyChoice("Final decision (1-3), or q to go back: ", "123qQ");
                    if (choice == 'q' || choice == 'Q')
                        break;
                    showEnding(choice, initialMarcusTrust, sharedEvidence,
                               leaderTrust, finalMarcusTrust, preservedArchive, skippedPuzzle);
                    return;
            }
        }
    }
}

void runGame(void)
  {
      char input[16];

      while (1)
      {
          mainMenu();

          readText(input, sizeof(input), 0);

          if (strlen(input) != 1)
          {
              sendText("Invalid selection.\r\n");
              continue;
          }

          switch (input[0])
          {
              case '1':
                  characterCreation();
                  break;

              case '2':
                  changeDifficulty();
                  break;

              case '3':
                  startGame();
                  break;

              case '4':
                  sendText("\r\nThank you for playing, ");
                  sendText(playerName);
                  sendText("!\r\n");
                  return;

              default:
                  sendText("Invalid selection.\r\n");
                  break;
          }
      }
  }

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{
    HAL_Init();

    SystemClock_Config();

    MX_GPIO_Init();
    MX_USART2_UART_Init();
    MX_DMA_Init();

    /* USER CODE BEGIN 2 */

    HAL_Delay(3000);

    runGame();

    /* USER CODE END 2 */

    while (1)
    {
    }
}
/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Configure the main internal regulator output voltage
  */
  if (HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE1) != HAL_OK)
  {
    Error_Handler();
  }
  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSI;
  RCC_OscInitStruct.PLL.PLLM = 1;
  RCC_OscInitStruct.PLL.PLLN = 10;
  RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV7;
  RCC_OscInitStruct.PLL.PLLQ = RCC_PLLQ_DIV2;
  RCC_OscInitStruct.PLL.PLLR = RCC_PLLR_DIV2;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }
  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_4) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief USART2 Initialization Function
  * @param None
  * @retval None
  */
static void MX_USART2_UART_Init(void)
{

  /* USER CODE BEGIN USART2_Init 0 */

  /* USER CODE END USART2_Init 0 */

  /* USER CODE BEGIN USART2_Init 1 */

  /* USER CODE END USART2_Init 1 */
  huart2.Instance = USART2;
  huart2.Init.BaudRate = 115200;
  huart2.Init.WordLength = UART_WORDLENGTH_8B;
  huart2.Init.StopBits = UART_STOPBITS_1;
  huart2.Init.Parity = UART_PARITY_NONE;
  huart2.Init.Mode = UART_MODE_TX_RX;
  huart2.Init.HwFlowCtl = UART_HWCONTROL_NONE;
  huart2.Init.OverSampling = UART_OVERSAMPLING_16;
  huart2.Init.OneBitSampling = UART_ONE_BIT_SAMPLE_DISABLE;
  huart2.AdvancedInit.AdvFeatureInit = UART_ADVFEATURE_NO_INIT;
  if (HAL_UART_Init(&huart2) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN USART2_Init 2 */

  /* USER CODE END USART2_Init 2 */

}

/**
  * Enable DMA controller clock
  */
static void MX_DMA_Init(void)
{

  /* DMA controller clock enable */
  __HAL_RCC_DMA1_CLK_ENABLE();

  /* DMA interrupt init */
  /* DMA1_Channel6_IRQn interrupt configuration */
  HAL_NVIC_SetPriority(DMA1_Channel6_IRQn, 0, 0);
  HAL_NVIC_EnableIRQ(DMA1_Channel6_IRQn);
  /* DMA1_Channel7_IRQn interrupt configuration */
  HAL_NVIC_SetPriority(DMA1_Channel7_IRQn, 0, 0);
  HAL_NVIC_EnableIRQ(DMA1_Channel7_IRQn);

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOH_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();
  __HAL_RCC_GPIOB_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);

  /*Configure GPIO pin : B1_Pin */
  GPIO_InitStruct.Pin = B1_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_IT_FALLING;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  HAL_GPIO_Init(B1_GPIO_Port, &GPIO_InitStruct);

  /*Configure GPIO pin : LD2_Pin */
  GPIO_InitStruct.Pin = LD2_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(LD2_GPIO_Port, &GPIO_InitStruct);

}

/* USER CODE BEGIN 4 */
/* If UART2 has received a byte from the user terminal this function
 * will be called.
 * dataAvail is used to indicate that the rx_buff has received new data and can be checked.
 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

