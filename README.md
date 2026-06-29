# animated-octo-rotary-phone
create table if not exists family_boprimary kedata jsonb not null,   updated_at timestamptz default now() );  alter table family_board enable row level security;  create policy "Allow anon read" on family_board   for select using (true);  create policy "Allow anon write" on family_board   for insert with check (true);  create policy "Allow ;
