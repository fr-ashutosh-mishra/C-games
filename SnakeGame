#include <windows.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>

/* ── Board dimensions ── */
#define ROWS      20
#define COLS      40
#define MAX_LEN   (ROWS * COLS)

/* ── Speed (ms per frame) ── */
#define SPEED_INIT  160
#define SPEED_MIN    50
#define SPEED_STEP   10

/* ── Symbols ── */
#define SYM_HEAD  'O'
#define SYM_BODY  'o'
#define SYM_WALL  '#'
#define SYM_EMPTY ' '

/* Fruit symbols */
const char FRUITS[] = { '*', '$', '%', '&', '?', '!' };
#define NUM_FRUITS 6

/* ── Direction ── */
typedef enum { UP, DOWN, LEFT, RIGHT } Dir;

/* ── Point ── */
typedef struct { int r, c; } Point;

/* ── Game state ── */
Point body[MAX_LEN];
int   length;
Dir   dir, next_dir;
Point fruit;
char  fruit_sym;
int   score, speed, paused, running;

/* ── Console handles ── */
HANDLE hOut;
HANDLE hIn;

/* ── Double buffer: we write to a char+color grid then flush once ── */
char  screen_ch  [ROWS + 4][COLS + 4];
WORD  screen_col [ROWS + 4][COLS + 4];

/* ── Console colors ── */
#define COL_WALL    (FOREGROUND_BLUE  | FOREGROUND_GREEN | FOREGROUND_INTENSITY)
#define COL_HEAD    (FOREGROUND_GREEN | FOREGROUND_INTENSITY)
#define COL_BODY    (FOREGROUND_GREEN)
#define COL_FRUIT   (FOREGROUND_RED   | FOREGROUND_INTENSITY)
#define COL_SCORE   (FOREGROUND_RED   | FOREGROUND_GREEN | FOREGROUND_INTENSITY)
#define COL_PAUSE   (FOREGROUND_RED   | FOREGROUND_BLUE  | FOREGROUND_INTENSITY)
#define COL_OVER    (FOREGROUND_RED   | FOREGROUND_INTENSITY)
#define COL_NORMAL  (FOREGROUND_RED   | FOREGROUND_GREEN | FOREGROUND_BLUE)

/* Board offset on screen */
#define BR0  2
#define BC0  2

/* ─────────────────────────────────────────
   Console helpers
   ───────────────────────────────────────── */
void goto_xy(int x, int y) {
    COORD c = { (SHORT)x, (SHORT)y };
    SetConsoleCursorPosition(hOut, c);
}

void hide_cursor() {
    CONSOLE_CURSOR_INFO ci = { 1, FALSE };
    SetConsoleCursorInfo(hOut, &ci);
}

void set_color(WORD attr) {
    SetConsoleTextAttribute(hOut, attr);
}

void set_console_size(int cols, int rows) {
    SMALL_RECT rect = { 0, 0, (SHORT)(cols - 1), (SHORT)(rows - 1) };
    COORD size      = { (SHORT)cols, (SHORT)rows };
    SetConsoleWindowInfo(hOut, TRUE, &rect);
    SetConsoleScreenBufferSize(hOut, size);
}

/* ─────────────────────────────────────────
   Clear screen buffer
   ───────────────────────────────────────── */
void buf_clear() {
    for (int r = 0; r < ROWS + 4; r++)
        for (int c = 0; c < COLS + 4; c++) {
            screen_ch[r][c]  = ' ';
            screen_col[r][c] = COL_NORMAL;
        }
}

void buf_set(int r, int c, char ch, WORD col) {
    if (r >= 0 && r < ROWS + 4 && c >= 0 && c < COLS + 4) {
        screen_ch[r][c]  = ch;
        screen_col[r][c] = col;
    }
}

/* Flush buffer to console in one sweep */
void buf_flush() {
    for (int r = 0; r < ROWS + 4; r++) {
        goto_xy(0, r);
        for (int c = 0; c < COLS + 4; c++) {
            set_color(screen_col[r][c]);
            putchar(screen_ch[r][c]);
        }
    }
    fflush(stdout);
}

/* ─────────────────────────────────────────
   Write a string into the buffer
   ───────────────────────────────────────── */
void buf_str(int r, int c, const char *s, WORD col) {
    for (int i = 0; s[i]; i++)
        buf_set(r, c + i, s[i], col);
}

/* ─────────────────────────────────────────
   Build the frame into the buffer
   ───────────────────────────────────────── */
void build_frame() {
    buf_clear();

    /* Score bar */
    char sbuf[80];
    sprintf(sbuf, " SNAKE   Score: %-4d  Length: %-4d  [P]ause  [Q]uit ",
            score, length);
    buf_str(0, BC0, sbuf, COL_SCORE);

    /* Walls */
    for (int c = 0; c <= COLS + 1; c++) {
        buf_set(BR0 - 1,    BC0 + c - 1, SYM_WALL, COL_WALL);
        buf_set(BR0 + ROWS, BC0 + c - 1, SYM_WALL, COL_WALL);
    }
    for (int r = 0; r < ROWS; r++) {
        buf_set(BR0 + r, BC0 - 1,    SYM_WALL, COL_WALL);
        buf_set(BR0 + r, BC0 + COLS, SYM_WALL, COL_WALL);
    }

    /* Fruit */
    buf_set(BR0 + fruit.r, BC0 + fruit.c, fruit_sym, COL_FRUIT);

    /* Snake body */
    for (int i = length - 1; i > 0; i--)
        buf_set(BR0 + body[i].r, BC0 + body[i].c, SYM_BODY, COL_BODY);

    /* Snake head */
    buf_set(BR0 + body[0].r, BC0 + body[0].c, SYM_HEAD, COL_HEAD);

    /* Pause overlay */
    if (paused) {
        buf_str(BR0 + ROWS / 2, BC0 + COLS / 2 - 5,
                "[ PAUSED ]", COL_PAUSE);
    }
}

/* ─────────────────────────────────────────
   Game over screen
   ───────────────────────────────────────── */
void draw_game_over() {
    buf_clear();

    /* Walls */
    for (int c = 0; c <= COLS + 1; c++) {
        buf_set(BR0 - 1,    BC0 + c - 1, SYM_WALL, COL_WALL);
        buf_set(BR0 + ROWS, BC0 + c - 1, SYM_WALL, COL_WALL);
    }
    for (int r = 0; r < ROWS; r++) {
        buf_set(BR0 + r, BC0 - 1,    SYM_WALL, COL_WALL);
        buf_set(BR0 + r, BC0 + COLS, SYM_WALL, COL_WALL);
    }

    int mid_r = BR0 + ROWS / 2;
    int mid_c = BC0 + COLS / 2;
    char line[64];

    buf_str(mid_r - 2, mid_c - 5, "* GAME OVER *",  COL_OVER);

    sprintf(line, "Final Score : %d", score);
    buf_str(mid_r,     mid_c - 9, line, COL_SCORE);

    sprintf(line, "Snake Length: %d", length);
    buf_str(mid_r + 1, mid_c - 9, line, COL_SCORE);

    buf_str(mid_r + 3, mid_c - 13,
            "Press [R] to restart, [Q] to quit", COL_NORMAL);

    buf_flush();
}

/* ─────────────────────────────────────────
   Fruit spawning
   ───────────────────────────────────────── */
int is_body(int r, int c) {
    for (int i = 0; i < length; i++)
        if (body[i].r == r && body[i].c == c) return 1;
    return 0;
}

void spawn_fruit() {
    do {
        fruit.r = rand() % ROWS;
        fruit.c = rand() % COLS;
    } while (is_body(fruit.r, fruit.c));
    fruit_sym = FRUITS[rand() % NUM_FRUITS];
}

/* ─────────────────────────────────────────
   Init / reset
   ───────────────────────────────────────── */
void init_game() {
    length   = 3;
    dir      = RIGHT;
    next_dir = RIGHT;
    score    = 0;
    speed    = SPEED_INIT;
    paused   = 0;
    running  = 1;

    for (int i = 0; i < length; i++) {
        body[i].r = ROWS / 2;
        body[i].c = COLS / 2 - i;
    }
    spawn_fruit();
}

/* ─────────────────────────────────────────
   Step
   ───────────────────────────────────────── */
void step() {
    /* Commit direction (no 180 reversal) */
    if (!( (next_dir == UP    && dir == DOWN)  ||
           (next_dir == DOWN  && dir == UP)    ||
           (next_dir == LEFT  && dir == RIGHT) ||
           (next_dir == RIGHT && dir == LEFT) ))
        dir = next_dir;

    Point nh = body[0];
    switch (dir) {
        case UP:    nh.r--; break;
        case DOWN:  nh.r++; break;
        case LEFT:  nh.c--; break;
        case RIGHT: nh.c++; break;
    }

    /* Wall hit */
    if (nh.r < 0 || nh.r >= ROWS || nh.c < 0 || nh.c >= COLS) {
        running = 0; return;
    }

    /* Self hit */
    for (int i = 0; i < length - 1; i++)
        if (body[i].r == nh.r && body[i].c == nh.c) { running = 0; return; }

    /* Ate fruit? */
    if (nh.r == fruit.r && nh.c == fruit.c) {
        memmove(&body[1], &body[0], length * sizeof(Point));
        length++;
        score += 10;
        if (score % 50 == 0 && speed > SPEED_MIN)
            speed -= SPEED_STEP;
        spawn_fruit();
    } else {
        memmove(&body[1], &body[0], (length - 1) * sizeof(Point));
    }
    body[0] = nh;
}

/* ─────────────────────────────────────────
   Non-blocking key check
   ───────────────────────────────────────── */
void poll_input() {
    /* Drain all available key events */
    INPUT_RECORD ir;
    DWORD count;
    while (1) {
        GetNumberOfConsoleInputEvents(hIn, &count);
        if (count == 0) break;
        ReadConsoleInput(hIn, &ir, 1, &count);
        if (ir.EventType != KEY_EVENT || !ir.Event.KeyEvent.bKeyDown) continue;

        WORD vk = ir.Event.KeyEvent.wVirtualKeyCode;
        switch (vk) {
            case VK_UP:    next_dir = UP;    break;
            case VK_DOWN:  next_dir = DOWN;  break;
            case VK_LEFT:  next_dir = LEFT;  break;
            case VK_RIGHT: next_dir = RIGHT; break;
            case 'W':      next_dir = UP;    break;
            case 'S':      next_dir = DOWN;  break;
            case 'A':      next_dir = LEFT;  break;
            case 'D':      next_dir = RIGHT; break;
            case 'P':
                paused = !paused;
                break;
            case 'Q':
                running = -1; /* signal quit */
                break;
        }
    }
}

/* Wait for a specific key (blocking) */
int wait_key() {
    FlushConsoleInputBuffer(hIn);
    while (1) {
        INPUT_RECORD ir;
        DWORD count;
        ReadConsoleInput(hIn, &ir, 1, &count);
        if (ir.EventType == KEY_EVENT && ir.Event.KeyEvent.bKeyDown) {
            WORD vk = ir.Event.KeyEvent.wVirtualKeyCode;
            if (vk == 'R') return 'R';
            if (vk == 'Q') return 'Q';
        }
    }
}

/* ─────────────────────────────────────────
   Main
   ───────────────────────────────────────── */
int main() {
    srand((unsigned)time(NULL));

    hOut = GetStdHandle(STD_OUTPUT_HANDLE);
    hIn  = GetStdHandle(STD_INPUT_HANDLE);

    /* Setup console */
    set_console_size(COLS + 6, ROWS + 6);
    SetConsoleTitle("Snake Game");
    SetConsoleMode(hIn, ENABLE_EXTENDED_FLAGS | ENABLE_WINDOW_INPUT | ENABLE_MOUSE_INPUT);
    hide_cursor();

restart:
    init_game();

    while (running == 1) {
        DWORD t0 = GetTickCount();

        poll_input();
        if (running == -1) goto quit;   /* Q pressed */

        if (!paused) {
            step();
            if (!running) break;
        }

        build_frame();
        buf_flush();

        /* Sleep for remainder of frame */
        DWORD elapsed = GetTickCount() - t0;
        if (elapsed < (DWORD)speed)
            Sleep(speed - elapsed);
    }

    if (running == 0) {
        draw_game_over();
        int k = wait_key();
        if (k == 'R') goto restart;
    }

quit:
    /* Restore console */
    set_color(COL_NORMAL);
    system("cls");
    printf("Thanks for playing! Final score: %d\n", score);
    return 0;
}
