# Sombra-
body {
  background-color: #f0f2f5;
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}

.cartao {
  background-color: #ffffff;
  width: 300px;
  padding: 24px;
  border-radius: 12px;
  text-align: center;
  /* Sombra na caixa: eixo-X | eixo-Y | desfoque | cor */
  box-shadow: 0px 8px 20px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

/* Efeito ao passar o mouse no cartão */
.cartao:hover {
  transform: translateY(-5px);
  box-shadow: 0px 12px 28px rgba(0, 0, 0, 0.25);
}

.titulo {
  color: #6c2bd9;
  /* Sombra no texto: eixo-X | eixo-Y | desfoque | cor */
  text-shadow: 2px 2px 4px rgba(108, 43, 217, 0.25);
}

.botao {
  background-color: #6c2bd9;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  margin-top: 12px;
  box-shadow: 0px 4px 10px rgba(108, 43, 217, 0.3);
  transition: 0.3s;
}

.botao:hover {
  filter: brightness(1.15); /* Efeito de brilho ao passar o mouse */
  transform: scale(1.05);
}
