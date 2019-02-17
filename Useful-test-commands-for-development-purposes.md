## For testing `--down`

    ./eta --down 0 "echo \"5 + $(date +%s) - \$(date +%s)\" | bc"

## For testing `--cont`

    ./eta --cont 100 "for n in \$(seq 0 100); do echo \$n; sleep .1; done"