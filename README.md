# .exe
    def start_adventure():
        print("You wake up in a strange room. There's a door to your left and a window to your right.")
        choice = input("Do you go left or right? ")
        if choice.lower() == "left":
            print("You open the door and find a talking cat. It demands tuna.")
        elif choice.lower() == "right":
            print("You look out the window and see a flock of flying pizzas.")
        else:
            print("You stand there confused. Nothing happens.")
