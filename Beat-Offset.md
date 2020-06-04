The Beat Offset value adjusts each beat at a non-zero seek time either backwards or forwards.

Beats are moved backwards closer to the beginning with a negative value.

Beats are moved forwards away from the beginning with a positive value.

This value is meant to be defined as -1/2 times length of the click used, which is -5ms for a 10ms "Ping (short)" click from Audacity's Rhythm Track generator.

Beats at shifted beyond 0 seconds will be justified to 0 seconds, which means the first beat will never be at a negative seek time.