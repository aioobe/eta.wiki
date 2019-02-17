## Simple 5 second counter

    ./eta 5 "echo \$((\$(date +%s)-$(date +%s)))"

## For testing `--start initial`

    ./eta --start initial $(($(date +%s)+5)) "date +%s"

## For testing `--down`

    ./eta --down 0 "echo \"5 + $(date +%s) - \$(date +%s)\" | bc"

## For testing `--cont`

    ./eta --cont 100 "for n in \$(seq 0 100); do echo \$n; sleep .1; done"