2015-12-06 Waveshare e-paper display investigation.

* Text which is too long will be truncated
* Procedure to display: clear -> set shape -> update
* Current consumption at 5V:
  * 96mA average for clearing
  * 44mA for Idle mode (running but not in STOP mode)
  * 2.7mA in STOP mode
* Current consumption of the STM32F1: (from datasheet)
  * ~10mA in RUN mode
  * 8mA in SLEEP mode

TODO: check peak consumption of the board.
