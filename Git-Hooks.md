# Git Hooks

Here the Git Hooks we use in this repository

## Pre Commit (.git/hooks/pre-commit)

```sh
#!/usr/bin/env sh

STAGED_FILES_CMD=`git diff --cached --name-only --diff-filter=ACMR HEAD | grep \\\\.php`

# Determine if a file list is passed
if [ "$#" -eq 1 ]
then
    oIFS=$IFS
    IFS=''
    SFILES="$1"
    IFS=$oIFS
fi
SFILES=${SFILES:-$STAGED_FILES_CMD}

echo "Applying \033[1;32mphp-cs-fixer\033[0m on committed files..."
for FILE in $SFILES
do
    vendor/bin/php-cs-fixer fix $FILE -q
    git add $FILE
done

exit 0
```

## Pre Push (.git/hooks/pre-push)

```sh
#!/usr/bin/env sh

# Code Style
echo -n "Code Style:    "
vendor/bin/php-cs-fixer fix src --dry-run 2> /dev/null 1> /tmp/hook_output
if [ $? != 0 ]; then
    echo "\033[1;31mKO\033[0m"
    cat /tmp/hook_output
    rm -rf /tmp/hook_output
    exit 1
fi
vendor/bin/php-cs-fixer fix tests --dry-run 2> /dev/null 1> /tmp/hook_output
if [ $? != 0 ]; then
    echo "\033[1;31mKO\033[0m"
    cat /tmp/hook_output
    rm -rf /tmp/hook_output
    exit 1
fi
echo "\033[1;32mOK\033[0m"

# Unit Tests
echo -n "Unit Tests:    "
php -d 'extension=xdebug.so' vendor/bin/phpunit --coverage-clover=coverage.xml 2> /dev/null 1> /tmp/hook_output
if [ $? != 0 ]; then
    echo "\033[1;31mKO\033[0m"
    cat /tmp/hook_output
    rm -rf /tmp/hook_output
    exit 1
fi
echo "\033[1;32mOK\033[0m"

# Coverage Checker1
echo -n "Code Coverage: "
php coverage-checker.php coverage.xml 50 2> /dev/null 1> /tmp/hook_output
if [ $? != 0 ]; then
    echo "\033[1;31mKO\033[0m"
    cat /tmp/hook_output
    rm -rf /tmp/hook_output
    exit 1
fi
echo "\033[1;32mOK\033[0m"

rm -rf /tmp/hook_output
```