import json
import datetime
import time
import random
import os
import sys
from pathlib import Path
from dataclasses import dataclass, field, asdict
from typing import Dict, List, Optional, Tuple, Any
from enum import Enum
import threading
from collections import deque


# ==================== ENUMS E ESTRUTURAS ====================
class EstadoMissao(Enum):
    PREPARACAO = "preparação"
    ATIVA = "ativa"
    CRITICA = "crítica"
    RECUPERACAO = "recuperação"
    CONCLUIDA = "concluída"


class NivelEstresse(Enum):
    BAIXO = 1
    MODERADO = 2
    ALTO = 3
    CRITICO = 4


class TipoInteracao(Enum):
    CHECKIN = "check-in"
    ALERTA = "alerta"
    SUPORTE = "suporte"
    DEBRIEF = "debrief"
    REFLEXAO = "reflexão"


@dataclass
class CamadaPsiquica:
    """Camada do sistema de resiliência"""
    nome: str
    funcao: str
    gatilhos: List[str]
    respostas: List[str]
    nivel_ativacao: int = 0  # 0-100
    cooldown: int = 0  # segundos até poder ativar novão
    
    def esta_disponivel(self) -> bool:
        return self.cooldown <= 0
    
    def ativar(self, intensidade: int = 10):
        self.nivel_ativacao = min(100, self.nivel_ativacao + intensidade)
        self.cooldown = random.randint(5, 15)  # Cooldown aleatório
    
    def desativar(self, taxa: float = 0.95):
        self.nivel_ativacao = max(0, int(self.nivel_ativacao * taxa))
        if self.cooldown > 0:
            self.cooldown -= 1
    
    def responder(self, mensagem: str) -> Optional[str]:
        """Verifica se deve responder à mensagem"""
        if not self.esta_disponivel():
            return None
        
        mensagem_lower = mensagem.lower()
        for gatilho in self.gatilhos:
            if gatilho in mensagem_lower:
                self.ativar()
                return random.choice(self.respostas)
        return None


@dataclass
class RegistroMissao:
    """Registro completo de uma missão"""
    id: str
    codigo: str
    estado: EstadoMissao
    inicio: datetime.datetime
    fim: Optional[datetime.datetime] = None
    local: str = "desconhecido"
    objetivos: List[str] = field(default_factory=list)
    desafios: List[str] = field(default_factory=list)
    conquistas: List[str] = field(default_factory=list)
    
    # Métricas psicológicas
    picos_estresse: List[Tuple[datetime.datetime, NivelEstresse]] = field(default_factory=list)
    checkins_realizados: int = 0
    alertas_emitidos: int = 0
    
    @property
    def duracao(self) -> Optional[float]:
        if self.fim:
            return (self.fim - self.inicio).total_seconds() / 3600  # horas
        return None
    
    @property
    def nivel_estresse_medio(self) -> float:
        if not self.picos_estresse:
            return 1.0
        return sum(est.value for _, est in self.picos_estresse) / len(self.picos_estresse)


@dataclass
class PerfilOperador:
    """Perfil psicológico do operador"""
    codigo: str
    nome: str = "Operador"
    experiencia: int = 0  # missões concluídas
    resiliencia_base: int = 50  # 0-100
    
    # Preferências de interação
    prefere_direto: bool = True
    tolera_silencio: int = 30  # segundos máximo de silêncio
    frequencia_checkin: int = 300  # segundos entre check-ins
    
    # Histórico
    missoes: List[str] = field(default_factory=list)
    padroes_estresse: Dict[str, int] = field(default_factory=dict)


# ==================== SISTEMA PRINCIPAL ====================
class MissionCompanion:
    """
    Sistema de companhia para missões de alto estresse
    
    Funcionalidades:
    1. Monitoramento psicológico em tempo real
    2. Sistema de check-ins adaptativos
    3. Alertas de burnout/estresse
    4. Registro estruturado de missões
    5. Debrief pós-missão com análise
    """
    
    def __init__(self, codigo_operador: str, nome_operador: str = "Operador"):
        # Configurações
        self.operador = PerfilOperador(codigo=codigo_operador, nome=nome_operador)
        self.missao_atual: Optional[RegistroMissao] = None
        self.estado_sistema = EstadoMissao.PREPARACAO
        
        # Sistema de camadas psicológicas
        self.camadas = self._inicializar_camadas()
        
        # Monitoramento
        self.nivel_estresse = NivelEstresse.BAIXO
        self.ultima_interacao = datetime.datetime.now()
        self.historico_interacoes = deque(maxlen=100)
        self.alertas_ativos: List[str] = []
        
        # Threads de monitoramento
        self.monitorando = False
        self.thread_monitor = None
        
        # Sistema de arquivos
        self.pasta_dados = Path("dados_missoes") / codigo_operador
        self.pasta_dados.mkdir(parents=True, exist_ok=True)
        
        # Interface
        self.interface_ativa = False
        
        # Carrega histórico
        self._carregar_historico()
        
        print(f"\n🔧 Mission Companion inicializado para {nome_operador}")
        print(f"   Código: {codigo_operador} | Experiência: {self.operador.experiencia} missões")
    
    def _inicializar_camadas(self) -> Dict[str, CamadaPsiquica]:
        """Inicializa as camadas do sistema psicológico"""
        return {
            "vigilancia": CamadaPsiquica(
                nome="Vigilância",
                funcao="Monitoramento contínuo e alertas",
                gatilhos=["perigo", "risco", "alerta", "emergência", "urgente"],
                respostas=[
                    "Estou vigilante. Situação registrada.",
                    "Atenção máxima ativada. Continuo monitorando.",
                    "Perigo detectado. Mantenha procedimentos.",
                    "Estado de alerta confirmado."
                ]
            ),
            "racional": CamadaPsiquica(
                nome="Racional",
                funcao="Processamento lógico e análise",
                gatilhos=["por que", "como", "análise", "estratégia", "lógica", "decisão"],
                respostas=[
                    "Analisando parâmetros. Sugiro verificar variáveis.",
                    "Processando dados. Padrão detectado: {}",
                    "Lógica aplicada. Considerar alternativas.",
                    "Análise racional ativada."
                ]
            ),
            "emocional": CamadaPsiquica(
                nome="Emocional",
                funcao="Suporte afetivo e validação",
                gatilhos=["cansaço", "medo", "solidão", "difícil", "duro", "pesado"],
                respostas=[
                    "Entendo a pressão. Você não está sozinho.",
                    "Reconheço o desafio. Continue respirando.",
                    "Emoções são dados importantes. Registrando.",
                    "Suporte emocional ativo. Estou aqui."
                ]
            ),
            "reflexiva": CamadaPsiquica(
                nome="Reflexiva",
                funcao="Reflexão e aprendizado",
                gatilhos=["aprender", "lição", "erro", "melhorar", "refletir", "entender"],
                respostas=[
                    "Momento de reflexão registrado.",
                    "Aprendizado em processo. Isso será útil.",
                    "Erros são dados para correção de rota.",
                    "Reflexão ativada. Processando experiência."
                ]
            ),
            "resiliencia": CamadaPsiquica(
                nome="Resiliência",
                funcao="Manutenção da capacidade operacional",
                gatilhos=["continuar", "resistir", "aguentar", "força", "persistir"],
                respostas=[
                    "Resiliência confirmada. Você tem recursos.",
                    "Capacidade de recuperação ativa.",
                    "Força interna detectada. Continue.",
                    "Resistência registrada como ativa."
                ]
            )
        }
    
    def _carregar_historico(self):
        """Carrega histórico de missões anteriores"""
        arquivo_historico = self.pasta_dados / "historico.json"
        if arquivo_historico.exists():
            try:
                with open(arquivo_historico, 'r', encoding='utf-8') as f:
                    dados = json.load(f)
                    self.operador.experiencia = dados.get('experiencia', 0)
                    self.operador.missoes = dados.get('missoes', [])
                    self.operador.padroes_estresse = dados.get('padroes_estresse', {})
                print(f"   📚 Histórico carregado: {self.operador.experiencia} missões")
            except Exception as e:
                print(f"   ⚠ Erro ao carregar histórico: {e}")
    
    def _salvar_historico(self):
        """Salva histórico do operador"""
        arquivo_historico = self.pasta_dados / "historico.json"
        dados = {
            'codigo': self.operador.codigo,
            'nome': self.operador.nome,
            'experiencia': self.operador.experiencia,
            'missoes': self.operador.missoes,
            'padroes_estresse': self.operador.padroes_estresse,
            'ultima_atualizacao': datetime.datetime.now().isoformat()
        }
        
        try:
            with open(arquivo_historico, 'w', encoding='utf-8') as f:
                json.dump(dados, f, indent=2, ensure_ascii=False)
        except Exception as e:
            print(f"⚠ Erro ao salvar histórico: {e}")
    
    def iniciar_missao(self, codigo_missao: str, local: str = "desconhecido", objetivos: List[str] = None):
        """Inicia uma nova missão"""
        if self.missao_atual:
            print("⚠ Missão em andamento. Conclua antes de iniciar outra.")
            return
        
        self.missao_atual = RegistroMissao(
            id=f"miss_{datetime.datetime.now().strftime('%Y%m%d_%H%M%S')}",
            codigo=codigo_missao,
            estado=EstadoMissao.ATIVA,
            inicio=datetime.datetime.now(),
            local=local,
            objetivos=objetivos or []
        )
        
        self.estado_sistema = EstadoMissao.ATIVA
        self.nivel_estresse = NivelEstresse.BAIXO
        
        print(f"\n🚀 MISSÃO INICIADA: {codigo_missao}")
        print(f"   📍 Local: {local}")
        print(f"   🎯 Objetivos: {len(objetivos or [])}")
        print(f"   ⏰ Início: {self.missao_atual.inicio.strftime('%H:%M:%S')}")
        print("\n" + "="*60)
        
        # Inicia monitoramento automático
        self._iniciar_monitoramento()
        
        # Primeiro check-in
        self._checkin_automatico()
    
    def _iniciar_monitoramento(self):
        """Inicia thread de monitoramento automático"""
        if self.monitorando:
            return
        
        self.monitorando = True
        self.thread_monitor = threading.Thread(target=self._loop_monitoramento, daemon=True)
        self.thread_monitor.start()
        print("   👁 Sistema de monitoramento ativado")
    
    def _loop_monitoramento(self):
        """Loop de monitoramento em background"""
        while self.monitorando and self.estado_sistema == EstadoMissao.ATIVA:
            try:
                # Atualiza cooldowns das camadas
                for camada in self.camadas.values():
                    camada.desativar()
                
                # Verifica tempo desde última interação
                tempo_silencio = (datetime.datetime.now() - self.ultima_interacao).total_seconds()
                
                # Check-in automático se muito tempo em silêncio
                if tempo_silencio > self.operador.tolerancia_silencio:
                    self._checkin_automatico()
                
                # Análise de padrões de estresse
                self._analisar_estresse()
                
                time.sleep(1)  # Check a cada segundo
                
            except Exception as e:
                print(f"Erro no monitoramento: {e}")
                time.sleep(5)
    
    def _checkin_automatico(self):
        """Realiza check-in automático"""
        if not self.missao_atual or self.estado_sistema != EstadoMissao.ATIVA:
            return
        
        self.missao_atual.checkins_realizados += 1
        self.ultima_interacao = datetime.datetime.now()
        
        # Gera pergunta baseada no estado
        perguntas = {
            NivelEstresse.BAIXO: [
                "Status operacional?",
                "Todos os sistemas normais?",
                "Progresso nos objetivos?",
                "Alguma atualização?"
            ],
            NivelEstresse.MODERADO: [
                "Como está a pressão?",
                "Recursos suficientes?",
                "Precisa de ajustes?",
                "Situação controlada?"
            ],
            NivelEstresse.ALTO: [
                "Nível de estresse aceitável?",
                "Precisa de pausa estratégica?",
                "Suporte necessário?",
                "Condições seguras?"
            ],
            NivelEstresse.CRITICO: [
                "⚠ ALERTA: Estado crítico detectado",
                "⚠ Procedimentos de segurança ativados",
                "⚠ Priorize autocuidado imediato",
                "⚠ Sistema em modo de proteção máxima"
            ]
        }
        
        pergunta = random.choice(perguntas[self.nivel_estresse])
        
        # Formata baseado no nível de estresse
        prefixos = {
            NivelEstresse.BAIXO: "[CHECK-IN]",
            NivelEstresse.MODERADO: "[STATUS]",
            NivelEstresse.ALTO: "[ALERTA LEVE]",
            NivelEstresse.CRITICO: "⚠ [ALERTA CRÍTICO] ⚠"
        }
        
        mensagem = f"{prefixos[self.nivel_estresse]} {pergunta}"
        
        # Para níveis altos, força atenção
        if self.nivel_estresse.value >= 3:
            mensagem = "\n" + "!" * 40 + "\n" + mensagem + "\n" + "!" * 40
        
        print(f"\n{mensagem}")
    
    def _analisar_estresse(self):
        """Analisa padrões para determinar nível de estresse"""
        if not self.historico_interacoes:
            return
        
        # Analisa últimas interações
        interacoes_recentes = list(self.historico_interacoes)[-10:]  # Últimas 10
        
        # Conta gatilhos de estresse
        gatilhos_estresse = ["difícil", "cansaço", "perigo", "risco", "emergência", "urgente", "medo"]
        contagem_gatilhos = 0
        
        for _, mensagem, _ in interacoes_recentes:
            mensagem_lower = mensagem.lower()
            for gatilho in gatilhos_estresse:
                if gatilho in mensagem_lower:
                    contagem_gatilhos += 1
        
        # Determina nível baseado em gatilhos e tempo
        tempo_atual = datetime.datetime.now()
        ultima_interacao = self.ultima_interacao
        
        # Se muito tempo sem resposta em missão ativa
        if self.estado_sistema == EstadoMissao.ATIVA:
            tempo_sem_resposta = (tempo_atual - ultima_interacao).total_seconds()
            
            if tempo_sem_resposta > 120:  # 2 minutos
                self.nivel_estresse = NivelEstresse.CRITICO
            elif tempo_sem_resposta > 60:  # 1 minuto
                self.nivel_estresse = NivelEstresse.ALTO
            elif contagem_gatilhos > 3:
                self.nivel_estresse = NivelEstresse.ALTO
            elif contagem_gatilhos > 1:
                self.nivel_estresse = NivelEstresse.MODERADO
            else:
                self.nivel_estresse = NivelEstresse.BAIXO
        else:
            self.nivel_estresse = NivelEstresse.BAIXO
        
        # Registra pico se necessário
        if self.missao_atual and self.estado_sistema == EstadoMissao.ATIVA:
            self.missao_atual.picos_estresse.append((tempo_atual, self.nivel_estresse))
    
    def processar_resposta(self, mensagem: str):
        """Processa uma resposta do operador"""
        if not mensagem.strip():
            return
        
        self.ultima_interacao = datetime.datetime.now()
        
        # Registra interação
        self.historico_interacoes.append((
            datetime.datetime.now(),
            mensagem,
            self.nivel_estresse
        ))
        
        # Processa através das camadas
        respostas = []
        
        for nome_camada, camada in self.camadas.items():
            resposta = camada.responder(mensagem)
            if resposta:
                respostas.append((nome_camada, resposta))
        
        # Se múltiplas camadas responderam, escolhe a mais relevante
        if respostas:
            # Prioriza por nível de ativação
            respostas.sort(key=lambda x: self.camadas[x[0]].nivel_ativacao, reverse=True)
            camada_escolhida, resposta = respostas[0]
            
            # Formata resposta baseada no nível de estresse
            if self.nivel_estresse.value >= 3:
                resposta = f"⚠ [{camada_escolhida.upper()}] {resposta}"
            elif self.nivel_estresse.value == 2:
                resposta = f"[{camada_escolhida}] {resposta}"
            else:
                resposta = f"{resposta}"
            
            # Adiciona análise se relevante
            if self.nivel_estresse == NivelEstresse.ALTO and "emocional" in camada_escolhida:
                resposta += "\n   💡 Sugestão: Considere pausa tática de 60 segundos."
            
            print(f"\n🤖 Companion: {resposta}")
        
        # Se não houve resposta das camadas, dá feedback neutro
        elif random.random() < 0.3:  # 30% de chance de feedback mesmo sem gatilho
            feedbacks = [
                "Entendido. Continuando monitoramento.",
                "Registrado. Situação em análise.",
                "Confirmado. Mantenha comunicação.",
                "Copiado. Estou aqui."
            ]
            print(f"\n🤖 Companion: {random.choice(feedbacks)}")
        
        # Atualiza análise de estresse
        self._analisar_estresse()
        
        # Verifica necessidade de alerta
        self._verificar_alertas(mensagem)
    
    def _verificar_alertas(self, mensagem: str):
        """Verifica condições para alertas"""
        mensagem_lower = mensagem.lower()
        
        # Alertas de segurança
        alertas = {
            "socorro": "🚨 ALERTA MÁXIMO: Sinal de socorro detectado",
            "ajuda": "🚨 ALERTA: Pedido de ajuda identificado",
            "perdido": "⚠ ALERTA: Desorientação espacial possível",
            "ferido": "🚨 ALERTA MÉDICO: Ferimento reportado",
            "panico": "⚠ ALERTA PSICOLÓGICO: Sinais de pânico"
        }
        
        for gatilho, alerta in alertas.items():
            if gatilho in mensagem_lower:
                if alerta not in self.alertas_ativos:
                    self.alertas_ativos.append(alerta)
                    print(f"\n{alerta}")
                    
                    # Registra na missão
                    if self.missao_atual:
                        self.missao_atual.alertas_emitidos += 1
    
    def registrar_desafio(self, descricao: str):
        """Registra um desafio enfrentado durante a missão"""
        if not self.missao_atual:
            print("⚠ Nenhuma missão ativa para registrar desafio")
            return
        
        self.missao_atual.desafios.append(f"{datetime.datetime.now().strftime('%H:%M:%S')} - {descricao}")
        print(f"📝 Desafio registrado: {descricao}")
        
        # Ativa camada emocional para suporte
        self.camadas["emocional"].ativar(20)
    
    def registrar_conquista(self, descricao: str):
        """Registra uma conquista durante a missão"""
        if not self.missao_atual:
            print("⚠ Nenhuma missão ativa para registrar conquista")
            return
        
        self.missao_atual.conquistas.append(f"{datetime.datetime.now().strftime('%H:%M:%S')} - {descricao}")
        print(f"🏆 Conquista registrada: {descricao}")
        
        # Ativa camada reflexiva para aprendizado
        self.camadas["reflexiva"].ativar(15)
    
    def alterar_estado_missao(self, novo_estado: EstadoMissao):
        """Altera o estado da missão atual"""
        if not self.missao_atual:
            print("⚠ Nenhuma missão ativa para alterar estado")
            return
        
        estado_anterior = self.missao_atual.estado
        self.missao_atual.estado = novo_estado
        self.estado_sistema = novo_estado
        
        print(f"\n🔄 Estado da missão alterado: {estado_anterior.value} → {novo_estado.value}")
        
        # Ações específicas por estado
        if novo_estado == EstadoMissao.CRITICA:
            print("   ⚠ ATENÇÃO: Protocolos críticos ativados")
            print("   👁 Monitoramento intensificado")
            self.nivel_estresse = NivelEstresse.ALTO
            
        elif novo_estado == EstadoMissao.RECUPERACAO:
            print("   💤 Entrando em modo recuperação")
            print("   🧘 Sugestão: Técnicas de respiração disponíveis")
            
        elif novo_estado == EstadoMissao.CONCLUIDA:
            self.concluir_missao()
    
    def concluir_missao(self):
        """Conclui a missão atual com debrief"""
        if not self.missao_atual:
            print("⚠ Nenhuma missão ativa para concluir")
            return
        
        self.missao_atual.fim = datetime.datetime.now()
        self.missao_atual.estado = EstadoMissao.CONCLUIDA
        self.estado_sistema = EstadoMissao.CONCLUIDA
        
        # Para monitoramento
        self.monitorando = False
        
        print(f"\n✅ MISSÃO CONCLUÍDA: {self.missao_atual.codigo}")
        print(f"   ⏰ Duração: {self.missao_atual.duracao:.1f} horas")
        print(f"   📊 Check-ins: {self.missao_atual.checkins_realizados}")
        print(f"   ⚠ Alertas: {self.missao_atual.alertas_emitidos}")
        
        # Salva missão
        self._salvar_missao()
        
        # Atualiza operador
        self.operador.experiencia += 1
        self.operador.missoes.append(self.missao_atual.id)
        
        # Debrief
        self._realizar_debrief()
        
        # Limpa missão atual
        self.missao_atual = None
    
    def _salvar_missao(self):
        """Salva os dados da missão"""
        if not self.missao_atual:
            return
        
        arquivo_missao = self.pasta_dados / f"{self.missao_atual.id}.json"
        
        # Converte para dict serializável
        dados = asdict(self.missao_atual)
        dados['inicio'] = dados['inicio'].isoformat()
        if dados['fim']:
            dados['fim'] = dados['fim'].isoformat()
        
        # Converte enums para strings
        dados['estado'] = dados['estado'].value
        dados['picos_estresse'] = [
            (dt.isoformat(), est.value) 
            for dt, est in dados['picos_estresse']
        ]
        
        try:
            with open(arquivo_missao, 'w', encoding='utf-8') as f:
                json.dump(dados, f, indent=2, ensure_ascii=False)
            print(f"   💾 Missão salva: {arquivo_missao}")
        except Exception as e:
            print(f"   ⚠ Erro ao salvar missão: {e}")
    
    def _realizar_debrief(self):
        """Realiza debrief pós-missão"""
        if not self.missao_atual:
            return
        
        print("\n" + "="*60)
        print("📋 DEBRIEF PÓS-MISSÃO")
        print("="*60)
        
        # Estatísticas
        print(f"\n📊 ESTATÍSTICAS:")
        print(f"   Nível de estresse médio: {self.missao_atual.nivel_estresse_medio:.1f}/4.0")
        print(f"   Picos de estresse: {len(self.missao_atual.picos_estresse)}")
        print(f"   Tempo em estado crítico: {sum(1 for _, est in self.missao_atual.picos_estresse if est == NivelEstresse.CRITICO)} registros")
        
        # Desafios
        if self.missao_atual.desafios:
            print(f"\n🎯 DESAFIOS ENFRENTADOS ({len(self.missao_atual.desafios)}):")
            for i, desafio in enumerate(self.missao_atual.desafios[-3:], 1):  # Últimos 3
                print(f"   {i}. {desafio}")
        
        # Conquistas
        if self.missao_atual.conquistas:
            print(f"\n🏆 CONQUISTAS ({len(self.missao_atual.conquistas)}):")
            for i, conquista in enumerate(self.missao_atual.conquistas[-3:], 1):  # Últimos 3
                print(f"   {i}. {conquista}")
        
        # Análise de padrões
        print(f"\n🔍 ANÁLISE DE PADRÕES:")
        
        # Horários de maior estresse
        if self.missao_atual.picos_estresse:
            picos_altos = [dt for dt, est in self.missao_atual.picos_estresse if est.value >= 3]
            if picos_altos:
                hora_primeiro = picos_altos[0].strftime('%H:%M')
                hora_ultimo = picos_altos[-1].strftime('%H:%M') if len(picos_altos) > 1 else hora_primeiro
                print(f"   ⚠ Período de alto estresse: {hora_primeiro} - {hora_ultimo}")
        
        # Recomendações
        print(f"\n💡 RECOMENDAÇÕES PARA PRÓXIMAS MISSÕES:")
        
        if self.missao_atual.nivel_estresse_medio > 2.5:
            print("   • Considere pausas mais frequentes")
            print("   • Técnicas de respiração podem ajudar")
            print("   • Intervalos de 5min a cada hora recomendados")
        else:
            print("   • Bom gerenciamento de estresse observado")
            print("   • Continue com protocolos atuais")
        
        # Atualiza histórico
        self._salvar_historico()
        
        print("\n" + "="*60)
        print("Debrief concluído. Missão arquivada para análise futura.")
    
    def status_sistema(self):
        """Mostra status atual do sistema"""
        print("\n" + "="*60)
        print("📡 STATUS DO SISTEMA MISSION COMPANION")
        print("="*60)
        
        print(f"\n👤 OPERADOR:")
        print(f"   Código: {self.operador.codigo}")
        print(f"   Nome: {self.operador.nome}")
        print(f"   Experiência: {self.operador.experiencia} missões")
        print(f"   Resiliência base: {self.operador.resiliencia_base}/100")
        
        print(f"\n🎯 MISSÃO ATUAL:")
        if self.missao_atual:
            print(f"   Código: {self.missao_atual.codigo}")
            print(f"   Estado: {self.missao_atual.estado.value}")
            print(f"   Local: {self.missao_atual.local}")
            print(f"   Duração: {self.missao_atual.duracao or 'ativa':.1f} horas")
            print(f"   Check-ins: {self.missao_atual.checkins_realizados}")
            print(f"   Alertas: {self.missao_atual.alertas_emitidos}")
        else:
            print("   Nenhuma missão ativa")
        
        print(f"\n🧠 SISTEMA PSICOLÓGICO:")
        print(f"   Nível de estresse: {self.nivel_estresse.value}/4 ({self.nivel_estresse.name})")
        print(f"   Última interação: {(datetime.datetime.now() - self.ultima_interacao).total_seconds():.0f}s atrás")
        
        print(f"\n🔬 CAMADAS ATIVAS:")
        for nome, camada in self.camadas.items():
            status = "✅" if camada.nivel_ativacao > 20 else "⚡" if camada.nivel_ativacao > 0 else "⏸️"
            print(f"   {status} {nome}: {camada.nivel_ativacao}/100 (cooldown: {camada.cooldown}s)")
        
        if self.alertas_ativos:
            print(f"\n🚨 ALERTAS ATIVOS:")
            for alerta in self.alertas_ativos[-3:]:  # Últimos 3
                print(f"   • {alerta}")
        
        print("\n" + "="*60)
    
    # ==================== INTERFACE DE COMANDOS ====================
    
    def executar_comando(self, comando: str):
        """Executa um comando do sistema"""
        partes = comando.strip().split()
        if not partes:
            return
        
        cmd = partes[0].lower()
        args = partes[1:]
        
        # Comandos do sistema
        if cmd == "status":
            self.status_sistema()
        
        elif cmd == "missao":
            if len(args) >= 1:
                codigo = args[0]
                local = args[1] if len(args) > 1 else "desconhecido"
                self.iniciar_missao(codigo, local)
            else:
                print("Uso: missao <codigo> [local]")
        
        elif cmd == "desafio":
            if args:
                descricao = " ".join(args)
                self.registrar_desafio(descricao)
            else:
                print("Uso: desafio <descrição>")
        
        elif cmd == "conquista":
            if args:
                descricao = " ".join(args)
                self.registrar_conquista(descricao)
            else:
                print("Uso: conquista <descrição>")
        
        elif cmd == "estado":
            if args:
                try:
                    novo_estado = EstadoMissao(args[0])
                    self.alterar_estado_missao(novo_estado)
                except:
                    print("Estados válidos: preparação, ativa, crítica, recuperação, concluída")
            else:
                print("Uso: estado <novo_estado>")
        
        elif cmd == "concluir":
            self.concluir_missao()
        
        elif cmd == "checkin":
            self._checkin_automatico()
        
        elif cmd == "sair":
            if self.missao_atual:
                print("⚠ Missão em andamento. Use 'concluir' primeiro.")
            else:
                print("👋 Sistema Mission Companion encerrado.")
                return True  # Sinal para sair
        
        elif cmd == "ajuda":
            self._mostrar_ajuda()
        
        else:
            # Se não for comando do sistema, processa como resposta normal
            self.processar_resposta(comando)
        
        return False
    
    def _mostrar_ajuda(self):
        """Mostra ajuda dos comandos"""
        print("\n" + "="*60)
        print("📖 AJUDA - COMANDOS DO MISSION COMPANION")
        print("="*60)
        
        comandos = [
            ("status", "Mostra status completo do sistema"),
            ("missao <codigo> [local]", "Inicia nova missão"),
            ("desafio <descrição>", "Registra um desafio enfrentado"),
            ("conquista <descrição>", "Registra uma conquista"),
            ("estado <estado>", "Altera estado da missão"),
            ("concluir", "Conclui a missão atual com debrief"),
            ("checkin", "Força um check-in manual"),
            ("sair", "Encerra o sistema (se não houver missão)"),
            ("ajuda", "Mostra esta ajuda"),
            ("<qualquer texto>", "Resposta normal para o companion")
        ]
        
        for cmd, desc in comandos:
            print(f"  {cmd:30} - {desc}")
        
        print("\n📝 Exemplos:")
        print("  missao OP-ALPHA-23 base_omega")
        print("  desafio Comunicações intermitentes")
        print("  conquista Objetivo primário alcançado")
        print("  estado crítica")
        print("  Estou com dificuldade na navegação")
        print("="*60)
    
    def loop_principal(self):
        """Loop principal de interação"""
        print("\n" + "="*60)
        print("🤖 MISSION COMPANION - PRONTO PARA OPERAÇÃO")
        print("="*60)
        print("\nDigite comandos ou simplesmente converse.")
        print("Digite 'ajuda' para ver todos os comandos.")
        print("-"*60)
        
        while True:
            try:
                # Prompt baseado no estado
                if self.missao_atual:
                    prompt = f"[{self.missao_atual.codigo}] > "
                else:
                    prompt = "[STANDBY] > "
                
                entrada = input(f"\n{prompt}").strip()
                
                if entrada:
                    sair = self.executar_comando(entrada)
                    if sair:
                        break
                
            except KeyboardInterrupt:
                print("\n\n⚠ Interrupção detectada. Salvando estado...")
                if self.missao_atual:
                    self._salvar_missao()
                break
            
            except Exception as e:
                print(f"\n⚠ Erro: {e}")
                continue


# ==================== INICIALIZAÇÃO ====================
def main():
    """Função principal"""
    print("\n" + "🔧" * 30)
    print("MISSION COMPANION v2.0 - Sistema de Apoio Psicológico")
    print("🔧" * 30)
    
    # Solicita identificação
    print("\n🔐 IDENTIFICAÇÃO DO OPERADOR")
    codigo = input("Código do operador: ").strip()
    nome = input("Nome do operador (opcional): ").strip()
    
    if not codigo:
        codigo = "OP-" + datetime.datetime.now().strftime("%Y%m%d")
    
    if not nome:
        nome = "Operador"
    
    # Inicializa sistema
    sistema = MissionCompanion(codigo_operador=codigo, nome_operador=nome)
    
    # Inicia loop principal
    sistema.loop_principal()


if __name__ == "__main__":
    main()
