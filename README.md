#include <stdio.h>

int main()
{
    double meal_cost, tax, tip, total_bill;
    double your_share, friend2_share, friend3_share;

    printf("Enter meal cost: ");
    scanf("%lf", &meal_cost);

    tax = meal_cost * 0.05;
    tip = meal_cost * 0.10;
    total_bill = meal_cost + tax + tip;

    double equal_share = total_bill / 3.0;

    your_share   = equal_share + (equal_share / 2.0);
    friend2_share = equal_share + (equal_share / 2.0);
    friend3_share = 0.0;

    printf("\nTotal bill: %.2lf\n", total_bill);
    printf("Each person should pay as follows:\n");
    printf("You: %.2lf\n", your_share);
    printf("Friend 2: %.2lf\n", friend2_share);
    printf("Friend 3: %.2lf\n", friend3_share);

    return 0;
}
