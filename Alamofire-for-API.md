Go to file and add packages if cocoa pods are not installed. 
type in this link https://github.com/Alamofire/Alamofire and add packages.


And every other info you need is on this   https://codewithchris.com/alamofire/



Just a data retrieving example for ALomfire is 👍 

    func fetchFilms() {
      // 1
      let request = AF.request("https://jsonplaceholder.typicode.com/users")
      // 2
        AF.request("https://jsonplaceholder.typicode.com/users")
          .validate()
          .responseDecodable(of: [Users].self) { (response) in
            guard let films = response.value else { return }
              print("HORA")
            print(films)
          }
    }


This uses user model that can be seen in the API caller function below.