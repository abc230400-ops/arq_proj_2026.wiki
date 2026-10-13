```mermaid
classDiagram
    class PropostaService
    class TrocaConcluidaEvent {
        propostaId
        itemId
        usuarioDonoId
        usuarioInteressadoId
        dataConclusao
    }

    class NotificarUsuariosListener
    class AtualizarAvaliacaoListener
    class RegistrarHistoricoListener
    class RegistrarLogEventoListener
    class AtribuirCreditosListener

    class LogEventoService
    class RegistroDeEventos {
        <<interface>>
        registrar(evento)
        buscarPorTipo(tipo)
        buscarTodos()
    }
    class RegistroDeEventosMongo
    class LogEvento

    class CalculadoraCreditoService
    class EstrategiaCredito {
        <<interface>>
    }
    class CreditoProduto
    class CreditoServico
    class CreditoExperiencia

    PropostaService ..> TrocaConcluidaEvent : publica
    NotificarUsuariosListener ..> TrocaConcluidaEvent : escuta
    AtualizarAvaliacaoListener ..> TrocaConcluidaEvent : escuta
    RegistrarHistoricoListener ..> TrocaConcluidaEvent : escuta
    RegistrarLogEventoListener ..> TrocaConcluidaEvent : escuta
    AtribuirCreditosListener ..> TrocaConcluidaEvent : escuta

    RegistrarLogEventoListener --> LogEventoService
    LogEventoService --> RegistroDeEventos
    RegistroDeEventosMongo ..|> RegistroDeEventos
    RegistroDeEventosMongo --> LogEvento

    AtribuirCreditosListener --> CalculadoraCreditoService
    CalculadoraCreditoService --> EstrategiaCredito
    CreditoProduto ..|> EstrategiaCredito
    CreditoServico ..|> EstrategiaCredito
    CreditoExperiencia ..|> EstrategiaCredito
```