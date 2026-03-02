# Branching Report

## Merge Statistics
- Total number of merges: [count]
- Fast-forward merges: [count]
- 3-way merges: [count]
- Merges with conflicts: [count]

## Branch History
[Вставьте вывод команды git log --graph --oneline --all]
*   a7ccdb7 (HEAD -> main, origin/main) Merge branch 'documentation'
|\  
| * be4f525 (documentation) Documentation update
|/  
*   b5b9c2c Merge feature/header-update with conflict resolution
|\  
| * 949d659 Update header to v2.0
* | 469d12c Customize blog title
|/  
*   a853ba3 Merge branch 'feature/design'
|\  
| * 1c86923 Improve design and add navigation
* | 2712be2 Add comments section
|/  
* 47ebe14 Add posts page and functionality
* 0fb8051 Initial project setup
## Lessons Learned
[Опишите 2-3 предложениями, что вы узнали о ветвлении и слиянии]
1. При слиянии если нет конфликта отрабатывает FF, что бы принудительно сосздать коммит слияния можно использовать --no-ff
2. При конфликте можно внести исправления в файл добавить в индекс и закомитить, либо отменить слияние git merge --abort  и выбрать версию автоматически git merge -X ours feature/branch что бы изменения были из main и git merge -X theirs feature/branch что бы изменения были из feature/branch
