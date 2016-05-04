module_list {
  byte frequency
  function *function_pointer
  byte last_run = 0
}

int AddModule(byte frequency, function *function_pointer) frequency can be between 1-255


timer1_decl() { //runs 255 a second, increments timer1 variable
  timer1++;  //when 255 is hit, wraps around to 0
}


main() {
 for(;;) {
   for (int x;x<module_count;x++) {
     if (timer1 > (module_list[module_count].last_run + module_list[module_count].frequency) {
        module_list[module_count].function_pointer();
        module_list[module_count].last_run=timer1;
     }
   }  
 }

}

/*
allows module to be run between 1 and 255 per second, takes advantage of byte overflow wrap around, so once 255 is hit, reverst back to 0   for example if last_run is 250, and timer1 reach 11, last_run+20 will equal 10, so it will trigger since timer is greater
*
