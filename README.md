Sistema-Cadastro-Alunos/
│
├── sistema_alunos.py
├── alunos.db   (vai ser criado automaticamente)
└── README.md

import sqlite3

# Conectar ao banco (cria o arquivo se não existir)
conexao = sqlite3.connect("alunos.db")
cursor = conexao.cursor()

# Criar tabela
cursor.execute("""
CREATE TABLE IF NOT EXISTS alunos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    idade INTEGER,
    curso TEXT
)
""")
conexao.commit()


# Função para cadastrar aluno
def cadastrar_aluno():
    nome = input("Digite o nome do aluno: ")
    idade = int(input("Digite a idade: "))
    curso = input("Digite o curso: ")

    cursor.execute("INSERT INTO alunos (nome, idade, curso) VALUES (?, ?, ?)",
                   (nome, idade, curso))
    conexao.commit()
    print("✅ Aluno cadastrado com sucesso!\n")


# Função para listar alunos
def listar_alunos():
    cursor.execute("SELECT * FROM alunos")
    alunos = cursor.fetchall()

    print("\n📋 Lista de Alunos:")
    for aluno in alunos:
        print(f"ID: {aluno[0]} | Nome: {aluno[1]} | Idade: {aluno[2]} | Curso: {aluno[3]}")
    print()


# Função para atualizar aluno
def atualizar_aluno():
    id_aluno = int(input("Digite o ID do aluno que deseja atualizar: "))
    novo_nome = input("Novo nome: ")
    nova_idade = int(input("Nova idade: "))
    novo_curso = input("Novo curso: ")

    cursor.execute("""
        UPDATE alunos 
        SET nome = ?, idade = ?, curso = ?
        WHERE id = ?
    """, (novo_nome, nova_idade, novo_curso, id_aluno))
    
    conexao.commit()
    print("✏️ Aluno atualizado com sucesso!\n")


# Função para deletar aluno
def deletar_aluno():
    id_aluno = int(input("Digite o ID do aluno que deseja deletar: "))

    cursor.execute("DELETE FROM alunos WHERE id = ?", (id_aluno,))
    conexao.commit()
    print("🗑️ Aluno deletado com sucesso!\n")


# Menu principal
def menu():
    while True:
        print("===== SISTEMA DE CADASTRO DE ALUNOS =====")
        print("1 - Cadastrar aluno")
        print("2 - Listar alunos")
        print("3 - Atualizar aluno")
        print("4 - Deletar aluno")
        print("5 - Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            cadastrar_aluno()
        elif opcao == "2":
            listar_alunos()
        elif opcao == "3":
            atualizar_aluno()
        elif opcao == "4":
            deletar_aluno()
        elif opcao == "5":
            print("Encerrando sistema...")
            break
        else:
            print("❌ Opção inválida!\n")


menu()
conexao.close()
