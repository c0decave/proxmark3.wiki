

Android compile bug:  
In src/cmdlf.c around line 260. I guess that the version of clang or cc in termux is older and simply does not like the former construction although it is defined const properbly the variable LF_CMDREAD_EXTRA_SYMBOLS is troubleing it. As LF_CMDREAD... is defined as 4, i simply replaced the payload_header_size with the result of 12 + (3*4). This is of course just a workaround. Would be interesting to figure if replacing LF_CMDREAD... with a const or something else fixes the issue.

   
```const uint8_t payload_header_size = 12 + (3 * LF_CMDREAD_MAX_EXTRA_SYMBOLS);```
```struct p {```
        ```uint32_t delay;```
        ```uint16_t period_0;```
        ```uint16_t period_1;```
        ```uint8_t  symbol_extra[LF_CMDREAD_MAX_EXTRA_SYMBOLS];```
        ```uint16_t period_extra[LF_CMDREAD_MAX_EXTRA_SYMBOLS];```
        ```uint32_t samples : 31;```
        ```bool     verbose : 1;```
 ```//       uint8_t data[PM3_CMD_DATA_SIZE - payload_header_size ];```
        ```uint8_t data[PM3_CMD_DATA_SIZE - 24];```
