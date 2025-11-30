https://docs.sqlc.dev/en/latest/overview/install.html 

After installing sqlc to our project we could do the following.

We researched sqlc as a potential ORM tool for Golang. This could result in less boilerplate code inside of our Go functions and instead use the generated functions from the ORM tool sqlc. 

We'd make a file called users.sql with the following inside: 

```
-- name: GetSpecificUser :one
SELECT * FROM USERS WHERE id = $1;
```

We'd then run sqlc generate inside our terminal which will then generate Go functions that will execute this query against the schema we've given. 

The generated Go function will look something like this
```
func (h *UserHandler) GetSpecificUser(w http.ResponseWriter, r *http.Request) {
    idStr := mux.Vars(r)["id"]
    id, err := strconv.Atoi(idStr)
    if err != nil {
        http.Error(w, "invalid id", http.StatusBadRequest)
        return
    }

    user, err := h.Queries.GetSpecificUser(r.Context(), int32(id))
    if err != nil {
        http.Error(w, "user not found", http.StatusNotFound)
        return
    }

    json.NewEncoder(w).Encode(map[string]string{"user": user})
}
```
This generated function should be used to perform the query, potentially inside of a function where we'd like to perform data manipulation or transformation into a desired result we'd like to present at our frontend.

Afterwards we need to define the route inside of our main() function. It could look something like this: 
```
func main() {
    dbConn, err := db.InitDB()
    if err != nil {
        log.Fatal(err)
    }

    queries := db.New(dbConn) 
    uh := &handlers.UserHandler{Queries: queries}

    r := mux.NewRouter()
    r.HandleFunc("/users/{id}", uh.GetSpecificUser).Methods("GET")

    log.Println("Server running on :8080")
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

HTTP request is received at `GET /users/4` where Gorilla will extract the id 4 and use this id inside of the Go function that was generated above from the query `SELECT * FROM USERS WHERE id = $1;`