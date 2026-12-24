/*
 * readme.c
 * Profile of Muhammad Okasha
 *
 * Build:  gcc -Wall -Wextra -std=c99 -o readme readme.c
 * Run:    ./readme
 */

#include <stdio.h>

static void print_rule(void)
{
    printf("------------------------------------------------------------\n");
}

static void print_section(const char *title)
{
    printf("\n%s\n", title);
}

int main(void)
{
    print_rule();
    printf("  Muhammad Okasha\n");
    printf("  C programmer and Computer Science student\n");
    print_rule();

    print_section("About");
    printf("  Location:  Swabi, Khyber Pakhtunkhwa, Pakistan\n");
    printf("  Language:  C\n");

    print_section("Education");
    printf("  BCS, COMSATS University Islamabad, Abbottabad Campus\n");
    printf("  College, PEF College, Peshawar\n");
    printf("  School, Shahzad Children Academy, Swabi\n");

    print_section("Contact");
    printf("  GitHub:    github.com/mokashakhan034-rgb/mokashakhan034-rgb\n");
    printf("  Email:     mokashakhan034@gmail.com\n");
    printf("  Phone:     +92 324 7129852\n");
    printf("  Instagram: @moka.shakhan034\n");

    print_rule();
    return 0;
}
