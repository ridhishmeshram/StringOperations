    #include <stdio.h>

    int main() {
    char s1[100], s2[100];
    char copy[100], join[200];
    int i, j, len1 = 0, len2 = 0;

    printf("Enter first word: ");
    scanf("%s", s1);

    printf("Enter second word: ");
    scanf("%s", s2);

    // Count length of first word
    for(i = 0; s1[i] != '\0'; i++) {
        len1++;
    }

    // Count length of second word
    for(i = 0; s2[i] != '\0'; i++) {
        len2++;
    }

    printf("\nLength of first word: %d", len1);
    printf("\nLength of second word: %d", len2);

    // Check both are same or not
    int same = 1;
    if(len1 != len2) {
        same = 0;
    } else {
        for(i = 0; i < len1; i++) {
            if(s1[i] != s2[i]) {
                same = 0;
                break;
            }
        }
    }

    if(same)
        printf("\nBoth are same");
    else
        printf("\nBoth are not same");

    // Copy first word
    for(i = 0; s1[i] != '\0'; i++) {
        copy[i] = s1[i];
    }
    copy[i] = '\0';
    printf("\nCopied word: %s", copy);

    // Join two words
    for(i = 0; s1[i] != '\0'; i++) {
        join[i] = s1[i];
    }
    for(j = 0; s2[j] != '\0'; j++) {
        join[i] = s2[j];
        i++;
    }
    join[i] = '\0';

    printf("\nJoined word: %s\n", join);

    return 0;
    }
