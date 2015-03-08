Sometimes, it is useful to see how long a process takes. You can use timers for this:

    START_TIMER(ATimer, 1);

    sleep(1);

    STOP_TIMER(ATimer);

When the timer is stopped, how long it was running for will be printed. The first argument to `START_TIMER` is the name of the timer. The second is the number of repetitions for which the code should be run. You can put timers anywhere within test cases.