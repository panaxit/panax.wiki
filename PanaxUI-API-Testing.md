# 1. Install global modules

## **jasmine-node** (Unit Testing)
    npm install -g jasmine-node

## **frisby** (API testing)
    npm install -g frisby
> \* Note: due to a bug frisby might have to be installed locally (issue link)

# 2. Run specs

Run all:

    jasmine-node spec/

Run individually:

    jasmine-node spec/<TEST_NAME>_spec.js