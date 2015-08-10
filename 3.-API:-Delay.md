**Function:**  

    /*******************************************************************************
     * FUNCTION: vTaskDelay
     *
     * PARAMETERS:
     * ~ xTicksToDelay - The amount of time in tick periods to delay.
     *
     * RETURN:
     * ~ void
     *
     * DESCRIPTIONS:
     * Pause for the given period.
     *
     *******************************************************************************/
    void vTaskDelay(const TickType_t xTicksToDelay);

**Example:**  

    while (1) {
        // Toggle blue LED every 500ms.
        LEDB ^= 1;
        vTaskDelay(500 / portTICK_RATE_MS);
    }