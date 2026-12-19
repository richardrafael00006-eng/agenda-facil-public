# Agende Fácil

Sistema web para controle de reservas, clientes, pagamentos, permutas e despesas.

## Publicação

Este repositório contém a interface estática do Agende Fácil e usa o Supabase como backend. O deploy é feito pelo GitHub Actions para GitHub Pages.

## Segurança

A interface usa a chave pública do Supabase. A segurança dos dados depende das políticas de autenticação e Row Level Security (RLS) configuradas no projeto Supabase. Nunca coloque chaves secretas ou service_role neste repositório.

## Estado

A publicação ainda depende da ativação do GitHub Pages em Settings → Pages → Build and deployment → Source: GitHub Actions.
