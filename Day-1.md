* algorithms are like a recipe
* Node was built on v8 which was developed for chrome and is an environment for running javascript
* package.json controls how things are run
* modules are a way to split up pages of code for better organization
* module - group of code that can be used on other pages than it was originally made on (module.exports = function () {}  and  const x = require(./path)  is how to set it up)
* If you add object to the file being exported, it will cover up anything being exported outside of that object as the exported info is originally an object
* how to set up tests: describe('x', () => { it('returns y', () => { const res = thing; expect(res).toBe('y')} })