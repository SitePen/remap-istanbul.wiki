# Intern - How To

The page answers the question of how to utilize `remap-istanbul` with [Intern][https://theintern.github.io/].

## Configuration

Your project's `package.json` will need both `intern` and `remap-istanbul` as development dependencies:

```json
{
	"name": "my-awesome-project",
	"devDependencies": {
		"intern": "^3.0.0",
		"remap-istanbul": ">=0.3.0"
	}
}
```

Then you need to make sure you run `npm install` before proceeding.

## Usage

In order to have Intern generate a JSON coverage report, you will need to instruct Intern to utilize the JsonCoverage reporter.  Running Intern 3 runner from a command line, from the root of your project path would look like this:

```sh
node_modules/.bin/intern-runner config=tests/intern reporters=Console reporters=node_modules/remap-istanbul/lib/intern-reporters/JsonCoverage
```

By default, when the test run completes a `./coverage-final.json` file will be created against your built code.  In order to have this remapped to the source code, you will then need to run `remap-istanbul`.  From the command line, this would look like this:

```sh
node_modules/.bin/remap-istanbul -i coverage-final.json -o coverage-mapped.json
```

This would then output a `./coverage-mapped.json` that has been remapped to your source files.

## References

There are a lot more options and ways of invoking Intern and `remap-istanbul` and this *How To* is not exhaustive.  Please refer to the appropriate documentation to better understand all the options available to you:

 - [Intern](https://theintern.github.io/)
 - [remap-istanbul](Home)
