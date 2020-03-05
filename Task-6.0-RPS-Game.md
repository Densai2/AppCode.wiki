# Description
The user will play rock, paper and scissors with the computer. The computer will change their choice each time.
# Class Diagram
![image](https://user-images.githubusercontent.com/61013618/76032865-bc471500-5f32-11ea-90af-c9f31709c99d.png)
# Use Case Diagram
![image](https://user-images.githubusercontent.com/61013618/76033639-9589de00-5f34-11ea-9218-6691aaa1af80.png)
# Screenshots
![image](https://user-images.githubusercontent.com/61013618/75979214-eddec280-5ed7-11ea-96e0-71b6aa38b358.png)
# Test plan
| Test | Data                                               | Expected | Actual | Comment |
|------|----------------------------------------------------|----------|--------|---------|
| Draw | Player chooses rock, computer chooses rock         | Draw     | Draw   | Ok      |
| Win  | Player chooses rock, computer chooses scissors     | Win      | Win    | Ok      |
| Lose | Player chooses rock, computer chooses paper        | Lose     | Lose   | Ok      |
| Draw | Player chooses scissors, computer chooses scissors | Draw     | Draw   | Ok      |
| Win  | Player chooses scissors, computer chooses paper    | Win      | Win    | Ok      |
| Lose | Player chooses scissors, computer chooses rock     | Lose     | Lose   | Ok      |
| Draw | Player chooses paper, computer chooses paper       | Draw     | Draw   | Ok      |
| Win  | Player chooses paper, computer chooses rock        | Win      | Win    | Ok      |
| Lose | Player chooses paper, computer chooses scissors    | Lose     | Lose   | Ok      |
# Success Evaluation
The game works perfectly except when the user types in words instead of numbers. Otherwise, the game works as expected.