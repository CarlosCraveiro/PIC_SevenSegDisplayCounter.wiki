# Documentação do Projeto
## Sumário
## Introdução
## Implementação
## Comparação com Implementação em Assembly 8051
```asm
ORG 0  ; Set start of program


MENU:               ; Start menu: this subroutine waits for the user to start the counter.
    JNB P2.0, MAIN  ; If user presses button SW0, then jump to MAIN subroutine.
    SJMP MENU       ; Do unconditional jump back to menu, if the user has not chosen to start.

    ORG 76H         ; Set address for Lookup Table
; Those are the hexadecimal values to display 0 to 9 on the 7-segment displays, in their respective order.
SEGMENT_TABLE: DB 0xC0, 0xF9, 0xA4, 0xB0, 0x99, 0x92, 0x82, 0xF8, 0x80, 0x90


    ORG 2AH         ; Set address for MAIN subroutine
MAIN:               ; Set up Timer 0 for a 1-second delay
    MOV TMOD, #0x02 ; Set counter to MOD 0x02, in which the counter issues an interrupt 
                    ; every time that it overflows, and restarts automatically.
                    ; The counter register TL0 is reinitialized every cycle at the value stored in TH0.
    MOV TH0, #0x06  ; Set initial count value to 6, since we want to count from 0 to 250.
    MOV TL0, #0x06  ; Set counter register to 6, otherwise in the first cycle it will be set to zero.

; Configure interrupt
    SETB ET0        ; Enable Timer 0 interrupt 
    SETB EA         ; Enable global interrupts

; Start Timer 0
    SETB TR0        ; Starts counter
    MOV DPTR, #SEGMENT_TABLE ;
```