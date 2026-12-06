<h4>
    
```golang
// writen in golang because i <3 golang

package main

type User struct {
	FirstName   string
	LastName    string
	Age         int
	Nationality string
}

func NewUser() *User {
	return &User{
		FirstName:   "Uvindu",
		LastName:    "Weerasooriya",
		Age:         20,
		Nationality: "Sri Lankan",
	}
}

func (u *User) ShortBio() string {
	return "Hey, I just like to make some little projects to study for study. Software Dev..."
}

func (u *User) Languages() []string {
	return []string{Python", "Java", "TypeScript", "HTML", "CSS"}
}

func (u *User) Tools() []string {
	return []string{"FastAPI", "React", "Spring Boot", "Docker", "Git"}
}

func (u *User) WorkingIn() string {
	return "Unemployed :("
}
```
</h4>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=uvindusl&label=Stalkers&color=2ec27e&style=for-the-badge" alt="uvindusl" /> </p>
