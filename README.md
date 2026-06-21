books = []

def add_book():
    book_id = input("Enter Book ID: ")
    title = input("Enter Book Title: ")
    author = input("Enter Author Name: ")

    book = {
        "id": book_id,
        "title": title,
        "author": author
    }

    books.append(book)
    print("Book added successfully!\n")


def view_books():
    if len(books) == 0:
        print("No books available.\n")
    else:
        print("\nBook List:")
        for book in books:
            print(f"ID: {book['id']}")
            print(f"Title: {book['title']}")
            print(f"Author: {book['author']}")
            print("-" * 20)


def search_book():
    search_title = input("Enter book title to search: ")

    for book in books:
        if book["title"].lower() == search_title.lower():
            print("\nBook Found!")
            print(f"ID: {book['id']}")
            print(f"Title: {book['title']}")
            print(f"Author: {book['author']}\n")
            return

    print("Book not found.\n")


def delete_book():
    book_id = input("Enter Book ID to delete: ")

    for book in books:
        if book["id"] == book_id:
            books.remove(book)
            print("Book deleted successfully!\n")
            return

    print("Book not found.\n")


while True:
    print("===== Library Book Management System =====")
    print("1. Add Book")
    print("2. View Books")
    print("3. Search Book")
    print("4. Delete Book")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_book()

    elif choice == "2":
        view_books()

    elif choice == "3":
        search_book()

    elif choice == "4":
        delete_book()

    elif choice == "5":
        print("Thank you!")
        break

    else:
        print("Invalid choice. Try again.\n")
