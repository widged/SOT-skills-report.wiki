# Generating fake data

Go to [json generator](http://www.json-generator.com/)

Use this:

    [
      '{{repeat(5, 7)}}', // change the max number to 700 once you are satisfied that it works
      {
        _id: '{{objectId()}}',
        index: '{{index()}}',
        name: '{{firstName()}} {{surname()}}',
        skills: function (tags) {
          var proficiency = ['theoretical', 'practical', 'interested in learning']
          return ["javascript", "java", "c#", "php", "android", "jquery", "python", "html", "c++", "ios", "mysql", "css", "sql", "asp.net", "objective-c", "ruby-on-rails", ".net", "iphone", "c", "arrays", "ruby", "sql-server", "ajax", "json", "regex", "xml", "angularjs", "asp.net-mvc", "linux", "wpf", "r", "django", "database", "node.js", "eclipse", "xcode"].map(function(d) {
            return {skill: d, level: tags.integer(0, 2)} });
            
        }
      }
    ]